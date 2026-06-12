# Research: sources/llvm-project/libc/utils/hdrgen/hdrgen/type.py

## Purpose
Defines hdrgen type symbols, including optional feature guards and parsing helpers for function signature dependency discovery.

## Important APIs/Data Structures
- Classes: `Type`.
- Functions: None visible in this file.
- Module dependencies/imports: `hdrgen.symbol`.

## Control Flow
A type renders as an include-backed declaration marker, optionally wrapped in a feature guard. Static parsing helpers reduce C declarator fragments to `Type` names used by `HeaderFile.includes()`.

## Dependencies
- Python imports: `hdrgen.symbol`.

## Integration Points
- Integrates with `sources/llvm-project/libc/utils/hdrgen/tests/test_integration.py`, the `hdrgen` CLI wrappers, and CMake `check-hdrgen` wiring.

## Risks
Declarator parsing intentionally handles common libc signatures rather than the whole C grammar. Guarded types must line up with macro header metadata in YAML or header generation fails.

## Test/Build Signals
- Primary signal is the hdrgen integration suite, especially generated output comparisons under `tests/expected_output`. CMake exposes this through `hdrgen_integration_test` and `check-hdrgen` when full libc build testing is enabled.
