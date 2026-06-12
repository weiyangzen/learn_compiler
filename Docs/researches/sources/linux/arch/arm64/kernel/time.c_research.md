# Research: sources/linux/arch/arm64/kernel/time.c

## Purpose
- Performs arm64 time subsystem initialization and provides profiling PC extraction.
- Bridges generic kernel time setup with the architected timer and paravirtual time hooks.

## Important APIs/Data Structures
- `time_init()` is the main architecture init entry.
- `profile_pc(struct pt_regs *regs)` walks a stack to find a non-lock-function PC for profiling.
- `profile_pc_cb` is the stack-walk callback used by `arch_stack_walk`.

## Control Flow
- `time_init` initializes OF clocks, probes timers, sets up hrtimer broadcast, reads the architected timer rate, derives `lpj_fine`, and finally initializes paravirtual time.
- `profile_pc` walks the current task stack from the supplied registers until it finds a useful sample PC outside lock functions.

## Dependencies
- Depends on `clocksource/arm_arch_timer.h`, generic timer/clocksource init, OF clock probing, and `arch_stack_walk`.
- Uses `pv_time_init()` to integrate paravirtual time after the physical timer is ready.

## Integration Points
- Provides the arm64 architecture hook for time initialization during boot.
- Links scheduler/profiler sampling to the stack unwinder instead of raw register PC sampling.

## Risks
- Boot panics if `arch_timer_get_rate()` returns zero, so timer discovery is a hard prerequisite.
- `profile_pc` quality depends on unwind quality; bad frame chains degrade profiler attribution.

## Test/Build Signals
- The explicit `panic("Unable to initialise architected timer.")` is a strong early-boot validation point.
- `EXPORT_SYMBOL(profile_pc)` shows external profiling code depends on this file.
