# Research: sources/llvm-project/libc/utils/hdrgen/hdrgen/macro.py

## Purpose
Represents a macro listed in hdrgen YAML, including optional literal value and optional macro-header include source.

## Important APIs/Data Structures
- Classes: `Macro`.
- Functions: None visible in this file.
- Module dependencies/imports: `hdrgen.symbol`.

## Control Flow
Macros are accumulated on `HeaderFile`, rendered in the public API, and also drive include generation when `macro_header` is present. Guarded types can reference macro names and require matching macro header metadata.

## Dependencies
- Python imports: `hdrgen.symbol`.

## Integration Points
- Integrates with `sources/llvm-project/libc/utils/hdrgen/tests/test_integration.py`, the `hdrgen` CLI wrappers, and CMake `check-hdrgen` wiring.

## Risks
Macro values and header names are trusted from YAML. Missing `macro_header` for guard macros prevents guarded type generation.

## Test/Build Signals
- Primary signal is the hdrgen integration suite, especially generated output comparisons under `tests/expected_output`. CMake exposes this through `hdrgen_integration_test` and `check-hdrgen` when full libc build testing is enabled.
