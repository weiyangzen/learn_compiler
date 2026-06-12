# Research: sources/linux/drivers/clocksource/timer-realtek.c

## Purpose
This file exposes a Realtek system timer compare channel as a clockevent-only source based on a free-running 64-bit timestamp register.

## Important APIs/Data Structures
The implementation uses a global `systimer_base` plus a static `timer_of rtk_timer_to`. Registration depends on `timer_of_init()`, `clockevents_config_and_register()`, and `TIMER_OF_DECLARE()`.

## Control Flow
`rtk_systimer_init()` initializes the timer base and IRQ via `timer_of`, caches the base globally, and registers the oneshot clockevent at a fixed 1 MHz rate. `rtk_syst_clkevt_next_event()` disables compare, reads the 64-bit timestamp, writes a new compare value, and re-enables compare; the IRQ handler disables compare again, clears the status bit, and dispatches the event.

## Dependencies
It depends on `timer-of`, MMIO compare/status registers, and the generic clockevents framework.

## Integration Points
The compatible string is `"realtek,rtd1625-systimer"` and the implementation only covers event delivery, not system timekeeping.

## Risks
The driver hard-codes the timer rate to 1 MHz and provides no clocksource registration, so another subsystem must own long-running timekeeping. It also assumes the compare channel can be safely disabled and rewritten around every event without lost wakeups.

## Test/Build Signals
Runtime signals are successful `timer_of_init()`, oneshot clockevent registration with the fixed min delta, and IRQ service that clears compare-match status reliably.
