# Research: sources/linux/arch/m68k/coldfire/pit.c

## Purpose
This file implements a Periodic Interrupt Timer backend that provides both a `clock_event_device` and a `clocksource` for supported ColdFire systems.

## Important APIs/Data Structures
- `cf_pit_clockevent`: `struct clock_event_device` with periodic and oneshot support.
- `cf_pit_set_periodic()`, `cf_pit_set_oneshot()`, `cf_pit_shutdown()`, `cf_pit_next_event()`: event-device operations.
- `pit_tick()`: PIT interrupt handler that acks the hardware, advances `pit_cnt`, and invokes the event handler.
- `pit_clk`: `struct clocksource` named `"pit"` backed by `pit_read_clk()`.
- `hw_timer_init()`: machine timer initialization entry used via `mach_sched_init`.

## Control Flow
`hw_timer_init()` fills in the clock-event parameters, registers the event device, requests `MCF_IRQ_PIT1`, and registers the PIT clocksource. In periodic mode the timer is programmed with `PIT_CYCLES_PER_JIFFY`; in oneshot mode it is enabled without reload until `cf_pit_next_event()` writes the next delta. `pit_read_clk()` combines the software `pit_cnt` accumulator with the current down-counter value to provide a continuous clocksource.

## Dependencies
The file depends on the PIT register block, generic clockevents/clocksource infrastructure, and a per-CPU mask helper even though the platform is effectively uniprocessor in practice.

## Integration Points
ColdFire BSP files that set `mach_sched_init = hw_timer_init` and enable `CONFIG_COLDFIRE_PIT_TIMER` route their timer infrastructure through this file. The generic kernel tick framework interacts with it through the clockevent API.

## Risks
The clocksource reconstruction depends on `pit_cnt` being updated exactly once per interrupt. If interrupts are lost or delayed significantly, timekeeping will drift. The oneshot mode also assumes callers provide a valid delta within the 16-bit timer range.

## Test/Build Signals
- Built when `CONFIG_COLDFIRE_PIT_TIMER` is selected.
- Runtime signals include successful IRQ registration, a registered `"pit"` clocksource, and working periodic or oneshot tick delivery.
- No self-tests exist.
