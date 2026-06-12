# Research: sources/linux/arch/s390/kernel/facility.c

## Purpose
Provides a tiny cached helper for determining how many doublewords the `stfle` instruction can return on the current machine.

## Important APIs/Data Structures
- `stfle_size()`: reads `__stfle_asm(&dummy, 1)`, converts the returned highest index to a count, caches it in a static `unsigned int`, and exports the result.
- Static `size` cache guarded with `READ_ONCE`/`WRITE_ONCE` to avoid repeated facility probing.

## Control Flow
- First call sees `size == 0`, issues the low-level `stfle` probe for one doubleword, adds one to the returned index, stores the result, and returns it.
- Later calls take the cached fast path and return without executing the facility instruction again.

## Dependencies
- Includes `asm/facility.h` for `__stfle_asm`.
- Uses `linux/export.h` and kernel memory-order helpers via the standard headers.

## Integration Points
- Other s390 feature-detection code can query `stfle_size()` instead of reissuing discovery instructions.
- The helper complements the broader facility-bit APIs in `asm/facility.h`.

## Risks
- The cache is process-global and assumes the visible `stfle` length is stable for the running kernel, which is appropriate for hardware capability discovery.
- An incorrect `__stfle_asm` contract would make the cached count wrong for all callers.

## Test/Build Signals
- The file exports exactly one symbol, so build-time integration is minimal.
- Runtime validation is indirect: any facility-bit consumer that iterates beyond the real returned length would fail if this helper were wrong.
- No local self-tests are present.
