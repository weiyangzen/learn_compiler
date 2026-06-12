# Research: sources/llvm-project/libc/utils/hdrgen/tests/input/func_guarding.yaml

## Purpose
hdrgen YAML fixture for `func_guarding.h` describing generated-header symbols and expected behaviors for integration tests.

## Important APIs/Data Structures
- Top-level YAML keys: `header`, `standards`, `functions`.
- Header field: `func_guarding.h`.
- Function or entry names visible: None visible in this file.
- Macro names visible: None visible in this file.
- Merge/template references: None visible in this file.

## Control Flow
This file has declarative control flow: generator scripts read the mapping, sort or filter entries where applicable, and render generated headers, documentation, or expected fixtures from the data.

## Dependencies
- Generator dependencies: consumed by `hdrgen` scripts; merge references are None visible in this file.

## Integration Points
- Integrates with `sources/llvm-project/libc/utils/hdrgen/tests/test_integration.py`, the `hdrgen` CLI wrappers, and CMake `check-hdrgen` wiring.

## Risks
Schema drift, misspelled symbol names, unsorted entries, or stale merge/template references can change generated output or make integration tests fail. Because the file is declarative, many errors surface only when the generator is run.

## Test/Build Signals
- Primary signal is the hdrgen integration suite, especially generated output comparisons under `tests/expected_output`. CMake exposes this through `hdrgen_integration_test` and `check-hdrgen` when full libc build testing is enabled.
