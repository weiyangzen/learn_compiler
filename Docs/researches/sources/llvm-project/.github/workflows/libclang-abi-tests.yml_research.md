# Research: sources/llvm-project/.github/workflows/libclang-abi-tests.yml

## Purpose
Compares libclang ABI between a baseline release ref and the current change.

## Important APIs/data structures
Jobs are `abi-dump-setup`, matrix `abi-dump`, and `abi-compare`; outputs include baseline/latest refs and artifact names.

## Control flow
Setup derives LLVM version and variables, dump jobs build baseline and latest libraries and upload ABI dumps, then compare downloads artifacts and runs ABI compliance comparison.

## Dependencies
Depends on the get-llvm-version action, checkout, CMake/Ninja, ABI tooling container/toolchain, upload/download artifacts.

## Integration points
Protects libclang's public ABI compatibility across releases and PRs.

## Risks
Baseline ref derivation and ABI tool noise can produce false positives; artifact names must stay synchronized.

## Test/build signals
Uploaded dump artifacts and final compatibility report are the signals.
