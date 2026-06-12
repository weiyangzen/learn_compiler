# Research: sources/linux/drivers/clocksource/timer-owl.c

## Purpose
This file uses one Actions Owl timer channel as an up-counting clocksource/sched_clock and a second channel as a oneshot clockevent.

## Important APIs/Data Structures
The implementation keeps three global base pointers and a static `clock_event_device owl_clockevent`. Registration goes through `clocksource_mmio_init()`, `sched_clock_register()`, `clockevents_config_and_register()`, `request_irq()`, and `TIMER_OF_DECLARE()`.

## Control Flow
`owl_timer_init()` maps the block, derives source and event-channel bases by offset, fetches the `"timer1"` IRQ, enables the clocksource channel, registers the clocksource/sched_clock, resets the event channel, requests the IRQ, and registers the event device. `owl_timer_set_next_event()` reinitializes the event channel for each oneshot deadline.

## Dependencies
It depends on OF clocks, OF named IRQ lookup, MMIO access, and the generic clocksource/clockevent frameworks.

## Integration Points
The same init path is used for `"actions,s500-timer"`, `"actions,s700-timer"`, and `"actions,s900-timer"`.

## Risks
The driver exposes only oneshot events and assumes a fixed channel layout derived from hard-coded offsets. Because the event handler clears power-down state by writing the control register directly, wrong register semantics would break interrupt acknowledgement.

## Test/Build Signals
Signals include successful clocksource registration on the source channel, IRQ request for `"owl-timer"`, and a registered oneshot clockevent with the node name.
