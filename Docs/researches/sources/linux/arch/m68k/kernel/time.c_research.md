# Research: sources/linux/arch/m68k/kernel/time.c

## Purpose
This file provides m68k architecture glue for timer initialization, optional heartbeat LED behavior, persistent clock access, and optional registration of a generic RTC device backed by machine callbacks.

## Important APIs/data structures
Important symbols are `mach_random_get_entropy`, `mach_hwclk`, `mach_get_rtc_pll`, `mach_set_rtc_pll`, `timer_heartbeat()`, `read_persistent_clock64()`, `rtc_generic_get_time()`, `rtc_generic_set_time()`, `rtc_ioctl()`, `generic_rtc_ops`, `rtc_init()`, and `time_init()`.

## Control flow
`time_init()` just delegates to the machine scheduler/timer initializer `mach_sched_init()`. If enabled, `timer_heartbeat()` toggles a machine heartbeat callback using a load-sensitive period derived from `avenrun`. For classic m68k and Sun-3 builds, persistent clock reads come from `mach_hwclk`, and the optional generic RTC driver exposes read/set time and PLL ioctls through a small platform device registered at init time.

## Dependencies
It depends on machine callbacks from `asm/machdep.h`, the RTC subsystem, platform-device registration, and generic scheduler/loadavg state.

## Integration points
Board setup code installs the `mach_sched_init`, `mach_hwclk`, and optional PLL callbacks consumed here. Userspace sees the resulting RTC device when `CONFIG_RTC_DRV_GENERIC` is enabled.

## Risks
This layer assumes machine callbacks behave correctly and are safe during early time initialization. The generic RTC wrapper is intentionally thin; missing or partial callback implementations produce limited functionality or `-EINVAL`/`-EOPNOTSUPP`.

## Test/build signals
Runtime signals are successful timer bring-up, sensible system clock initialization, heartbeat LED activity when configured, and working generic RTC operations. Build coverage depends on machine class and RTC config.
