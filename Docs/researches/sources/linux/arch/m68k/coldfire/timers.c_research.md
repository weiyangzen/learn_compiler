# Research: sources/linux/arch/m68k/coldfire/timers.c

## Purpose
This file implements the generic ColdFire timer-module backend for system tick, clocksource support, and optional high-frequency profiling using a second hardware timer.

## Important APIs/Data Structures
- `mcftmr_tick()`: timer IRQ handler that clears reference/capture flags, advances `mcftmr_cnt`, and calls `legacy_timer_tick(1)`.
- `mcftmr_read_clk()`: clocksource reader combining the software accumulator with the current timer count.
- `mcftmr_clk`: `struct clocksource` named `"tmr"`.
- `hw_timer_init()`: timer initialization entry used by many BSPs.
- `init_timer_irq()`: programs autovector and IMR mapping for timer1 and optional timer2.
- Optional profiling helpers `coldfire_profile_tick()` and `coldfire_profile_init()`.

## Control Flow
`hw_timer_init()` disables timer1, computes cycles per jiffy, loads the reload register, enables periodic mode, registers the clocksource, configures timer IRQ routing through `init_timer_irq()`, and requests the timer IRQ. The handler acknowledges the timer, advances `mcftmr_cnt`, and emits a legacy tick. If high profiling is enabled, timer2 is separately configured in `coldfire_profile_init()` and its IRQ calls `profile_tick()`.

## Dependencies
The file depends on ColdFire timer registers, optional autovector IMR programming, clocksource infrastructure, and the profiling subsystem.

## Integration Points
Many BSP files install this file's `hw_timer_init()` through `mach_sched_init`. It integrates with either `intc.c` or other interrupt-controller backends depending on the SoC family's timer IRQ routing.

## Risks
The code has SoC-specific differences in timer reload register width, handled through `__raw_readtrr` / `__raw_writetrr`; using the wrong width would break timing. As with other clocksource backends, lost interrupts would desynchronize `mcftmr_cnt`.

## Test/Build Signals
- Built when `CONFIG_COLDFIRE_TIMERS` is selected.
- Runtime signals include working periodic timer interrupts, a registered `"tmr"` clocksource, and optional profiler interrupts.
- No dedicated tests are present.
