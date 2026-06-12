# Research: sources/linux/drivers/pps/kc.h

## Purpose
This header abstracts the optional PPS kernel-consumer implementation so the PPS core can call kernel-consumer hooks regardless of whether `CONFIG_NTP_PPS` is enabled.

## Important APIs/Data Structures
It declares or defines `pps_kc_bind()`, `pps_kc_remove()`, and `pps_kc_event()`. With `CONFIG_NTP_PPS`, they are external functions implemented in `kc.c`; otherwise inline stubs return `-EOPNOTSUPP` for binding and no-op for removal and events.

## Control Flow
There is no runtime control flow in the header. Compile-time configuration chooses real functions or stubs.

## Dependencies
The header depends on `linux/errno.h` and `linux/pps_kernel.h` for return codes and PPS data structures. Real declarations require `kc.c` to be linked when `CONFIG_NTP_PPS` is enabled.

## Integration Points
`pps.c` and `kapi.c` include this header to avoid scattered `#ifdef CONFIG_NTP_PPS` logic in ioctl, unregister, and event paths.

## Risks
When `CONFIG_NTP_PPS` is disabled, privileged `PPS_KC_BIND` requests will fail with `-EOPNOTSUPP` even though normal PPS userspace APIs continue to work. Any signature change must be applied to both declarations and stubs to avoid configuration-specific build failures.

## Test/Build Signals
Build both with and without `CONFIG_NTP_PPS` to verify the external and stub paths. Runtime without NTP PPS should reject kernel-consumer binding while still allowing PPS source registration and event fetch.
