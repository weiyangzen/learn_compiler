# Research: sources/linux/tools/testing/memblock/tests/alloc_helpers_api.h

## Purpose
This header declares the memblock allocation-helper test suite entry point.

## Important APIs/data structures
- `int memblock_alloc_helpers_checks(void);` runs the `memblock_alloc_from()` scenarios.
- `common.h` supplies the shared test harness declarations.

## Control flow
The header has no runtime control flow. It exists so the top-level memblock test runner can call the helper suite implemented in `alloc_helpers_api.c`.

## Dependencies
It depends on the `_MEMBLOCK_ALLOC_HELPERS_H` include guard and `common.h`.

## Integration points
It connects the helper allocation suite to the broader memblock tests while keeping individual scenario functions private.

## Risks
Risk is limited to declaration drift or missing inclusion if the runner name changes.

## Test/build signals
Successful compilation verifies the declaration is visible and consistent. Runtime pass/fail output comes from the C implementation.
