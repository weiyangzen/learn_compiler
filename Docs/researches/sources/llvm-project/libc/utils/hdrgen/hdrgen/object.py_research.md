# Research: sources/llvm-project/libc/utils/hdrgen/hdrgen/object.py

## Purpose
Represents public object declarations in libc generated headers, such as exported variables or named objects.

## Important APIs/Data Structures
- Classes: `Object`.
- Functions: None visible in this file.
- Module dependencies/imports: `hdrgen.symbol`.

## Control Flow
The class stores `object_name` and `object_type`, then renders an external object declaration within `HeaderFile.public_api()` ordering and standards comments.

## Dependencies
- Python imports: `hdrgen.symbol`.

## Integration Points
- Integrates with `sources/llvm-project/libc/utils/hdrgen/tests/test_integration.py`, the `hdrgen` CLI wrappers, and CMake `check-hdrgen` wiring.

## Risks
The type string is not deeply parsed here, so correctness depends on YAML authors and downstream compile coverage.

## Test/Build Signals
- Primary signal is the hdrgen integration suite, especially generated output comparisons under `tests/expected_output`. CMake exposes this through `hdrgen_integration_test` and `check-hdrgen` when full libc build testing is enabled.
