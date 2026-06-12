# Research: sources/linux/tools/testing/memblock/tests/alloc_api.h

## Purpose
This header exposes the allocation API test suite entry point for `alloc_api.c`.

## Important APIs/data structures
- `int memblock_alloc_checks(void);` is the only exported declaration.
- The header includes `common.h`, which provides the memblock test harness, assertions, and shared flags.

## Control flow
There is no runtime control flow in the header. Including code calls `memblock_alloc_checks()` to run all `memblock_alloc()` and `memblock_alloc_raw()` scenarios implemented in `alloc_api.c`.

## Dependencies
It depends on the include guard `_MEMBLOCK_ALLOCS_H` and on `common.h` for common test declarations.

## Integration points
The memblock test driver includes this header to wire the allocation suite into the overall self-test run. It keeps the concrete scenario functions private to `alloc_api.c`.

## Risks
The header is intentionally small; the main risk is declaration drift if the implementation's public runner is renamed or its signature changes.

## Test/build signals
Build success confirms the runner is declared consistently for callers. Runtime pass/fail signals come from `alloc_api.c`, not this header.
