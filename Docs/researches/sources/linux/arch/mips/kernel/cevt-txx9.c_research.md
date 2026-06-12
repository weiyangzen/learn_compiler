# Research: sources/linux/arch/mips/kernel/cevt-txx9.c

## Purpose
Provides both clocksource and clockevent support for TXx9 timer hardware, exposing a free-running counter for timekeeping and an interrupt-driven timer for event scheduling.

## Important APIs/Data Structures
Important APIs are `txx9_clocksource_init`, `txx9_clockevent_init`, `txx9_tmr_init`, `txx9_cs_read`, `txx9tmr_set_state_periodic`, `txx9tmr_set_state_oneshot`, `txx9tmr_set_next_event`, and `txx9tmr_interrupt`, plus the `txx9_clocksource` and `txx9_clock_event_device` structures.

## Control Flow
Clocksource init maps the timer block, configures it as a free-running counter, registers both the clocksource and sched_clock reader, and leaves it running. Clockevent init maps a timer instance, resets and programs it for interrupt mode, registers the clockevent device, and requests the IRQ; runtime state transitions then stop, clear, or reload the timer as needed.

## Dependencies
Depends on TXx9 timer register definitions, `ioremap`, the clocksource/clockevents/sched_clock frameworks, and a platform-supplied timer base address, IRQ, and bus clock.

## Integration Points
Integrated into TXx9-based boards as a combined timekeeping backend, with one timer instance acting as clocksource and another as event device if the platform uses both APIs.

## Risks
Because the file handles both free-running and interrupt modes, register programming order matters. A wrong bus clock or timer bit width yields drift, wrap issues, or missed interrupts.

## Test/Build Signals
Build signal is inclusion under `CONFIG_CEVT_TXX9`. Runtime evidence includes the boot log announcing the clockevent device and correct scheduler tick plus sched_clock behavior on TXx9 systems.
