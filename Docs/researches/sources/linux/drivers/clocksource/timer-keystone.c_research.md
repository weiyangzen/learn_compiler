# Research: sources/linux/drivers/clocksource/timer-keystone.c

## Purpose
This file implements a Keystone broadcast clockevent driver using the timer's 64-bit period registers but does not expose a separate clocksource.

## Important APIs/Data Structures
A single static `struct keystone_timer` holds MMIO base, cached `hz_period`, and the embedded `clock_event_device`. Core APIs are `request_irq()`, `clockevents_config_and_register()`, and `TIMER_OF_DECLARE()`.

## Control Flow
`keystone_timer_init()` maps the block, enables the input clock, resets/unresets the timer into 64-bit mode, computes the jiffy period, enables interrupt generation, requests the IRQ, and registers the clockevent. `keystone_timer_config()` is the shared helper for programming periodic or oneshot deadlines.

## Dependencies
The driver depends on OF clock, MMIO, and IRQ support plus the generic clockevents framework.

## Integration Points
It binds to `"ti,keystone-timer"` during early DT timer probing and provides a `cpu_possible_mask` clockevent suitable for broadcast-style use.

## Risks
There is no clocksource here, so another timer must supply system timekeeping. The code also relies on explicit I/O barriers rather than non-relaxed accessors, so ordering assumptions are central to correct programming.

## Test/Build Signals
Build/runtime signals are successful clock enable, IRQ request for `timer-keystone`, and a jiffy period derived from the enabled clock rate.
