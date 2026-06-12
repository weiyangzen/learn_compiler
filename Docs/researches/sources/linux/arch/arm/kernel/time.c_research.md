# Research: sources/linux/arch/arm/kernel/time.c

## Purpose
This file contains ARM-specific time support glue: RTC locking, profiling PC extraction, persistent clock registration, and fallback time initialization.

## Important APIs/data structures
- `profile_pc(struct pt_regs *regs)`.
- `read_persistent_clock64(struct timespec64 *ts)`.
- `register_persistent_clock(clock_access_fn read_persistent)`.
- `time_init()`.
- Globals: `rtc_lock` and internal `__read_persistent_clock` function pointer.

## Control flow
On SMP builds, `profile_pc()` returns the interrupted PC unless it lies inside lock functions, in which case it unwinds frames until it finds a more useful caller PC. Persistent clock support defaults to a dummy zero-valued reader until a platform registers a real implementation; registration is one-shot.

`time_init()` first defers to `machine_desc->init_time` if the platform provides one. Otherwise it initializes OF clocks, probes timers, and sets up high-resolution tick broadcast.

## Dependencies
- Generic clockchips/clocksource/tick/timekeeping subsystems.
- Machine descriptor timing hooks from `<asm/mach/time.h>`.
- ARM stack unwinding support for profiling.

## Integration points
- Used during early architecture time initialization.
- Supplies persistent-clock glue and profiling helpers to generic code.

## Risks
- Fallback initialization depends on DT clock/timer descriptions being correct.
- `profile_pc()` quality depends on unwind reliability and correct lock-function detection.

## Test/build signals
- Config gates include `CONFIG_SMP`, RTC/NVRAM selections for `rtc_lock`, and `CONFIG_COMMON_CLK`.
- Runtime signals include successful timer probe/clock init and sensible profiling PCs under SMP.
