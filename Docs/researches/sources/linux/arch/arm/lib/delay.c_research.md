# Research: sources/linux/arch/arm/lib/delay.c

## Purpose
- Selects and calibrates ARM delay backends, preferring timer-based delays when a suitable current-timer source exists and exporting that timing hook to the rest of the architecture.

## Important APIs/Data Structures
- Key C entry points include __ro_after_init, read_current_timer, cyc_to_ns, __timer_delay, __timer_const_udelay, __timer_udelay, register_current_timer_delay, calibrate_delay_is_known, calibration_delay_done.
- Important file-local types include struct arm_delay_ops.
- Exports visible symbols such as EXPORT_SYMBOL_GPL(read_current_timer);.

## Control Flow
- Initialization probes whether a monotonic current timer is usable, updates `arm_delay_ops` accordingly, and subsequent `udelay`/`ndelay` style calls dispatch through the chosen backend.

## Dependencies
- Direct dependencies include linux/clocksource.h, linux/delay.h, linux/init.h, linux/kernel.h, linux/module.h, linux/timex.h.

## Integration Points
- Supplies the `read_current_timer` hook and `arm_delay_ops` behavior consumed across the ARM timing and busy-wait infrastructure.

## Risks
- The main risk is architecture-specific behavior that is only exercised on the matching ARM core or board family.

## Test/Build Signals
- Primary signals are successful compilation of this object and any exported symbols, initcalls, or descriptor registrations it contributes.
