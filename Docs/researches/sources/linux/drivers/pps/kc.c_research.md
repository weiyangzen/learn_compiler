# Research: sources/linux/drivers/pps/kc.c

## Purpose
This file implements the optional PPS kernel-consumer API for feeding a selected PPS source directly into the kernel time discipline through `hardpps()`.

## Important APIs/Data Structures
`pps_kc_hardpps_dev` stores the single bound PPS source and `pps_kc_hardpps_mode` stores selected edge bits. `pps_kc_hardpps_lock` protects both. The exported-to-core functions are `pps_kc_bind()`, `pps_kc_remove()`, and `pps_kc_event()`.

## Control Flow
`pps_kc_bind()` binds or unbinds the single kernel consumer based on `pps_bind_args`. Edge value zero unbinds the current device; nonzero edge values bind the device if no other source is bound or if rebinding the same source. `pps_kc_remove()` clears the binding when the source is being removed. `pps_kc_event()` checks whether the event came from the bound source and matches the selected edge mask, then calls `hardpps()` with real and raw timestamps.

## Dependencies
The implementation depends on `CONFIG_NTP_PPS`, spinlocks, PPS kernel types, and the kernel time discipline's `hardpps()` function.

## Integration Points
`pps.c` handles the `PPS_KC_BIND` ioctl and calls `pps_kc_bind()`. `kapi.c` calls `pps_kc_event()` for every reported PPS event and `pps_kc_remove()` during source unregister. `kc.h` supplies stubs when this file is not built.

## Risks
Only one kernel consumer can be bound globally; attempts to bind another source fail. The bind path must not be called in interrupt context. Event delivery occurs under a spinlock and calls into the timekeeping discipline, so the operation must remain interrupt-safe. Tickless configurations disable this feature through Kconfig.

## Test/Build Signals
Build signal is `kc.o` included in `pps_core` when `CONFIG_NTP_PPS=y`. Runtime signals include successful `PPS_KC_BIND` ioctl from a privileged caller, `bound kernel consumer` logs, and `hardpps()` being invoked for matching events.
