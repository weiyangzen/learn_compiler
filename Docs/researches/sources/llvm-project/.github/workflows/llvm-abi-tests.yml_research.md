# Research: sources/llvm-project/.github/workflows/llvm-abi-tests.yml

## Purpose
Compares LLVM library ABI between a baseline release and the current change.

## Important APIs/data structures
Jobs are `abi-dump-setup`, matrix `abi-dump`, and `abi-compare`, with an additional symbol-list artifact.

## Control flow
Setup computes refs/version, dump jobs build baseline/latest ABI data, compare downloads both dumps plus symbol list and produces a compatibility report.

## Dependencies
Depends on get-llvm-version, checkout, CMake/Ninja, ABI tooling, artifact upload/download.

## Integration points
Protects LLVM shared library ABI and complements libclang-specific ABI checks.

## Risks
ABI baselines and symbol filters need maintenance as releases evolve; reports may need human interpretation.

## Test/build signals
ABI dump artifacts and uploaded compatibility report are the signals.
