# Research: sources/llvm-project/libc/utils/hdrgen/hdrgen/header.py

## Purpose
Implements the `HeaderFile` model that turns parsed libc header YAML into concrete public headers, proxy headers, JSON summaries, include lists, and validation errors.

## Important APIs/Data Structures
- Classes: `HeaderFile`.
- Functions: None visible in this file.
- Module dependencies/imports: `re`, `functools`, `pathlib`.

## Control Flow
Construction accumulates macros, types, enums, objects, functions, standards, merge metadata, and license text. Generation validates standards and guarded declarations, computes required includes from declared symbols and function signature types, renders comments, and fills a template through `%%public_api()`.

## Dependencies
- Python imports: `re`, `functools`, `pathlib`.

## Integration Points
- Integrates with `sources/llvm-project/libc/utils/hdrgen/tests/test_integration.py`, the `hdrgen` CLI wrappers, and CMake `check-hdrgen` wiring.

## Risks
Include inference depends on `Type.signature_types()` and compiler-header mappings; missing guards or noncanonical standards fail during validation. Merge behavior uses set union and sorting, so symbol equality and ordering directly affect output stability.

## Test/Build Signals
- Primary signal is the hdrgen integration suite, especially generated output comparisons under `tests/expected_output`. CMake exposes this through `hdrgen_integration_test` and `check-hdrgen` when full libc build testing is enabled.
