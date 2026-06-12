# Research: sources/llvm-project/libc/utils/hdrgen/hdrgen/symbol.py

## Purpose
Provides the common ordered/hashable base for hdrgen symbols so macros, types, enums, objects, and functions can be sorted and de-duplicated during merges.

## Important APIs/Data Structures
- Classes: `Symbol`.
- Functions: None visible in this file.
- Module dependencies/imports: `functools`.

## Control Flow
The class uses `functools.total_ordering` and the symbol `name` for equality, ordering, and hashing. Derived classes inherit this behavior and add rendering-specific fields.

## Dependencies
- Python imports: `functools`.

## Integration Points
- Integrates with `sources/llvm-project/libc/utils/hdrgen/tests/test_integration.py`, the `hdrgen` CLI wrappers, and CMake `check-hdrgen` wiring.

## Risks
Name-only identity means two declarations with the same name but different metadata collapse during set union merges. Sorting stability relies on all derived symbols having meaningful `name` values.

## Test/Build Signals
- Primary signal is the hdrgen integration suite, especially generated output comparisons under `tests/expected_output`. CMake exposes this through `hdrgen_integration_test` and `check-hdrgen` when full libc build testing is enabled.
