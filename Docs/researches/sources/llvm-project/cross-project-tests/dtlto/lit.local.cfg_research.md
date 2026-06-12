# Research: sources/llvm-project/cross-project-tests/dtlto/lit.local.cfg

## Purpose

`dtlto/lit.local.cfg` disables the DTLTO test directory unless the required compiler and x86 target features are available.

## Important APIs/Data Structures

- `config.available_features` supplies feature names.
- The required features are `clang` and `x86-registered-target`.
- `config.unsupported` disables the directory if any required feature is missing.

## Control Flow

The config evaluates an `any(...)` expression over the required feature tuple. If a feature is absent, lit marks the directory unsupported.

## Dependencies

It depends on parent lit setup adding `clang` and target registration features. Individual tests still add `REQUIRES: ld.lld` or `REQUIRES: lld-link` for linker-specific coverage.

## Integration Points

This local gate covers `ld-dtlto.c`, `link-dtlto.c`, and helper-script tests in the DTLTO directory. It keeps DTLTO tests out of configurations that cannot compile the minimal x86 ThinLTO inputs.

## Risks

The gate is coarse: it does not check the DTLTO distributor scripts or linker features directly, so individual tests remain responsible for those requirements.

## Test/Build Signals

When either feature is missing, lit should skip the directory. When present, tests proceed to their own `REQUIRES` and RUN-line checks.
