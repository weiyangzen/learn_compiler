# Research: sources/linux/drivers/net/ethernet/aquantia/atlantic/aq_utils.h

## Purpose
`aq_utils.h` provides atomic bit-mask helpers used across the Atlantic driver for object state flags.

## Important APIs/Data Structures
- `aq_utils_obj_set(atomic_t *flags, u32 mask)` atomically ORs a mask into a flag word.
- `aq_utils_obj_clear(atomic_t *flags, u32 mask)` atomically clears a mask.
- `aq_utils_obj_test(atomic_t *flags, u32 mask)` reads and tests a mask.

## Control Flow
Set and clear operations use a compare/exchange loop: read current flags, compute a new value, and retry until `atomic_cmpxchg()` observes the expected old value. Test is a simple atomic read and mask.

## Dependencies
It includes `aq_common.h` for kernel atomic and type declarations.

## Integration Points
`aq_nic.c` uses these helpers for NIC lifecycle, link-down, and PTP datapath flags. `aq_ptp.c` uses them to mark PTP datapath/filter state and hardware PTP availability. Hardware code uses them to check hardware error/unplug flags.

## Risks
- These helpers operate on a full atomic integer but accept `u32`; flag definitions must stay within that width.
- `aq_utils_obj_test()` is a relaxed atomic read; callers needing ordering must provide their own synchronization.

## Test/Build Signals
Build coverage is straightforward because the functions are inline. Runtime signals include stable concurrent flag updates during link transitions, reset/stop paths, PTP enable/disable, and hardware error handling.
