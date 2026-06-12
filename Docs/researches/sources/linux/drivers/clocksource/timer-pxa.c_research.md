# Research: sources/linux/drivers/clocksource/timer-pxa.c

## Purpose
This file supplies PXA OS timer support, using OSCR as a free-running clocksource/sched_clock and OSMR0 as a oneshot clockevent source.

## Important APIs/Data Structures
Global state includes `timer_base` and the `clock_event_device ckevt_pxa_osmr0`, with optional suspend snapshots of match registers and control state. Integration uses `clocksource_mmio_init()`, `sched_clock_register()`, `clockevents_config_and_register()`, `request_irq()`, and `TIMER_OF_DECLARE()`.

## Control Flow
`pxa_timer_dt_init()` maps the shared timer block, enables the clock, parses the timer0 IRQ, and calls `pxa_timer_common_init()`. That common path disables/clears interrupts, registers sched_clock and the clocksource, requests the IRQ, and registers the oneshot event device; suspend/resume save and restore OS timer registers while preserving minimum lead time.

## Dependencies
The driver depends on OF MMIO/IRQ/clock lookup, the generic timekeeping frameworks, and optional PM support.

## Integration Points
It binds to `"marvell,pxa-timer"` for DT systems and also exports `pxa_timer_nodt_init()` for legacy non-DT boards.

## Risks
The minimum safe compare lead time (`MIN_OSCR_DELTA`) is central to correctness; deadlines too close to the current counter are rejected with `-ETIME`. The timer block is shared with watchdog functionality, so external users must avoid conflicting register programming.

## Test/Build Signals
Signals include successful `"oscr0"` clocksource registration, IRQ setup for `"ost0"`, and correct suspend/resume restoration when PM is enabled.
