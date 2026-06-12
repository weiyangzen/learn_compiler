# Research: sources/linux/arch/m68k/coldfire/sltimers.c

## Purpose
This file implements Slice Timer based system-tick and optional profiling support for ColdFire systems that use the SLT hardware block.

## Important APIs/Data Structures
- `mcfslt_tick()`: system-timer IRQ handler that clears status, advances `mcfslt_cnt`, and calls `legacy_timer_tick(1)`.
- `mcfslt_read_clk()`: clocksource readout that combines software jiffy state with the current down-counter and pending-terminal-event state.
- `mcfslt_clk`: `struct clocksource` named `"slt"`.
- `hw_timer_init()`: machine timer initialization entry.
- Optional profiling helpers `mcfslt_profile_tick()` and `mcfslt_profile_init()` under `CONFIG_HIGHPROFILE`.
- `mcfslt_cycles_per_jiffy` and `mcfslt_cnt`: software state backing the timer and clocksource.

## Control Flow
`hw_timer_init()` computes cycles per jiffy from `MCF_BUSCLK`, loads timer 0, enables run/interrupt/timer bits, initializes `mcfslt_cnt`, requests the timer IRQ, and registers the clocksource. The IRQ handler clears timer status and advances the software accumulator. If profiling is enabled, `mcfslt_profile_init()` also requests a second IRQ and programs slice timer 1 to interrupt at `PROFILEHZ`.

## Dependencies
The file depends on Slice Timer register definitions, generic clocksource infrastructure, legacy timer tick support, and optional profiling hooks from `<linux/profile.h>`.

## Integration Points
ColdFire BSPs that choose `CONFIG_COLDFIRE_SLTIMERS` set `mach_sched_init` to `hw_timer_init` and route both timekeeping and profiling through this file.

## Risks
The clocksource must account for the fact that slice timers count down and that a terminal event may already be pending when sampled; mistakes here would produce backward time or double-counted cycles. Profiling support adds another timer resource and IRQ dependency.

## Test/Build Signals
- Built when `CONFIG_COLDFIRE_SLTIMERS` is selected.
- Runtime signals include a registered `"slt"` clocksource, working timer IRQs, and optional profiling interrupts at approximately 1013 Hz.
- No direct tests are present.
