# CantonExamples

Standalone Daml examples for building on Canton's Splice Token Standard.
Each example is a pair of sibling packages: a production package (templates
only, uploadable to a participant) and a `-test` package (daml-script
scenarios, never uploaded). Examples share vendored interface DARs and a
common repo layout, but each defines its own templates -- there is no
cross-example runtime dependency.

## Layout

| Path | Status | Description |
| --- | --- | --- |
| `dars/` | -- | Vendored Splice Token Standard interface DARs (shared, committed binaries; see `dars/README.md` for provenance and sha256). |
| `tokens/cip0056` + `tokens/cip0056-test` | present | Token Standard v1: a singleton, multi-instrument coin factory implementing `BurnMintFactory`, `TransferFactory`, and `AllocationFactory`. |
| `tokens/cip0056-metadata-service` | present | The off-ledger half of that example: a TypeScript reference implementation of the `splice-api-token-metadata-v1` registry API, which is where wallets read an instrument's name, symbol, and decimals. Not a Daml package. |
| `tokens/cip0112` + `tokens/cip0112-test` | planned | Token Standard v2: adds provider/account-holder fields to the coin, its own templates, its own vendored v2 DARs. Not yet extracted -- see "CIP0112 recipe" below. |

`multi-package.yaml` at the repo root lists every Daml package so `dpm build
--all` builds them all in dependency order; each production/`-test` package
pair is otherwise independent. `tokens/cip0056-metadata-service` is not a Daml
package and is absent from it.

A conforming token is not only templates. `InstrumentId` is an opaque
`(admin : Party, id : Text)` key, and the Token Standard puts display metadata
-- name, symbol, decimals -- in an off-ledger API served by the instrument
admin and discovered through scan / the app directory, not on the ledger.
Canton Coin's ledger id is `"Amulet"`; the string "Canton Coin" comes from the
DSO's scan app. `tokens/cip0056-metadata-service` is the reference
implementation of that API for the `tokens/cip0056` example.

## Prerequisites

- [dpm](https://docs.digitalasset.com), Digital Asset's Daml package manager:
  `curl -sSL https://get.digitalasset.com/install/install.sh | sh`
- The SDK version pinned by every `daml.yaml` in this repo:
  `dpm install 3.7.3`
- A JDK 21. The Daml toolchain runs on the JVM. `.devcontainer/` and CI use
  Eclipse Temurin 21.

## Build and test

```sh
# From the repo root: builds every package in multi-package.yaml, in order.
dpm build --all

# Run an example's test suite (daml-script), from its test package directory.
cd tokens/cip0056-test && dpm test
```

CI (`.github/workflows/daml.yml`) runs the same build and the
`tokens/cip0056-test` suite on each pull request and on each push to `dev`.
It also prints the main package id and the sha256 of the `token-cip0056` DAR.

## Audit scope

| Path | Scope |
| --- | --- |
| `tokens/cip0056` | In scope. This is the `token-cip0056` package that NTT vendors. |
| `tokens/cip0056-test` | Evidence. The Daml Script tests for `tokens/cip0056`. |
| `dars/*.dar` | Out of scope. These are the Splice Token Standard API DARs, copied verbatim from a Splice release. `dars/README.md` gives their sha256. |
| Open pull requests #3 (`cip0112`) and #6 (metadata service) | Out of scope. They are examples and are not part of the release. |

## Provenance

`tokens/cip0056` was extracted from
[`wormholelabs-xyz/native-token-transfers`](https://github.com/wormholelabs-xyz/native-token-transfers)
at commit `002e9ed1`, where it originated as the CIP-0056-only slice of a
Canton NTT (Native Token Transfers) coin registry. The production templates
(`Coin`, `CoinFactory`, `CoinTransfer`, `CoinAllocation`) had no dependency on
NTT/bridge-specific code even in the source repo -- they only import Splice's
Token Standard v1 interfaces and each other -- so the extraction is a rename
(`Wormhole.Ntt.*` to `Token.CIP0056.*`, `guardianGovernance` to `admin`) with
no logic changes. See `dars/README.md` for the vendored-DAR provenance and
`tokens/cip0056/README.md` for the example's own design notes.

## CIP0112 recipe

`tokens/cip0112` is not yet extracted. When it is, the source is the same NTT
repo one commit before the CIP-0056-only strip -- `002e9ed1~1` -- which still
carries the Token Standard v2 templates (`CoinAllocationV2` and the v2 coin
fields `provider`/`accountId`) alongside v1. This repo's layout anticipates
that extraction:

1. Create `tokens/cip0112` and `tokens/cip0112-test` mirroring
   `tokens/cip0056`'s shape; package names `token-cip0112` and
   `token-cip0112-test`.
2. Restore the four Token Standard v2 DARs into `/dars/` from NTT history
   (`git show 002e9ed1~1:canton/dars/…` in
   `wormholelabs-xyz/native-token-transfers`), verify each against the
   sha256 table in `002e9ed1~1:canton/dars/README.md`, and append rows plus a
   v2 provenance paragraph to `dars/README.md`.
3. Seed sources from the parent commit's combined v1+v2 files
   (`002e9ed1~1:canton/ntt/daml/Wormhole/Ntt/{Coin,CoinFactory,CoinTransfer,CoinAllocation,CoinAllocationV2}.daml`
   and the corresponding v2 test files), renamed into `Token.CIP0112.*`. Note
   that CIP0112's `Coin` is its own template (different fields and
   signatories from CIP0056's) -- see "Layering constraints" in
   `tokens/cip0056/README.md` for why genuine template sharing isn't possible
   across Token Standard versions.
4. Copy `TestUtils` from `tokens/cip0056-test` and extend it with v2 account
   helpers.
5. Append `./tokens/cip0112` and `./tokens/cip0112-test` to the root
   `multi-package.yaml`. No `tokens/cip0056` file needs to change.
