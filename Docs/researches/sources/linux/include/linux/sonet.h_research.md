# Research: sources/linux/include/linux/sonet.h

## Purpose
This header provides the kernel-side SONET/SDH physical-layer statistics wrapper and helper declarations corresponding to the UAPI SONET definitions.

## Important APIs/data structures
`struct k_sonet_stats` expands `__SONET_ITEMS` into a set of `atomic_t` counters. The exported helpers are `sonet_copy_stats()` and `sonet_subtract_stats()`, which operate between kernel atomic counters and `struct sonet_stats`.

## Control flow
Drivers accumulate counters in `k_sonet_stats`. When reporting or computing deltas, callers pass kernel counters to the helper functions, which copy or subtract values into a UAPI-compatible `sonet_stats` structure.

## Dependencies
It depends on `linux/atomic.h` for counter storage and `uapi/linux/sonet.h` for the item list and user-visible structure.

## Integration points
ATM or SONET-capable network drivers use this header to bridge interrupt-updated link statistics into ioctl or userspace reporting paths.

## Risks
The statistics layout is controlled by the UAPI macro list; changes must keep kernel and userspace structures aligned. Atomic counters reduce update races but callers still need sensible snapshot timing when deriving deltas.

## Test/build signals
Build signals include successful expansion of `__SONET_ITEMS`. Runtime signals include monotonically updated counters and correct user-visible copy/subtract results.
