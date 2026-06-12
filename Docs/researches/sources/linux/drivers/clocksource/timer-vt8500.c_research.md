# Research: sources/linux/drivers/clocksource/timer-vt8500.c

## Purpose
This file provides both a clocksource and a oneshot clockevent for VIA/Wondermedia VT8500-class hardware using a single MMIO timer block.

## Important APIs/Data Structures
- Global `regbase` holds the timer MMIO base.
- `clocksource` is a 32-bit continuous counter at 3 MHz; `clockevent` is a oneshot event device.
- `vt8500_timer_read()` reads the counter after waiting for access-status readiness.
- `vt8500_timer_set_next_event()` computes an absolute match value and enables interrupts.

## Control Flow
- `vt8500_timer_init()` maps registers, maps the IRQ, initializes control/status/match registers, registers the clocksource, installs the interrupt handler, and registers the clockevent.
- Interrupts are handled by `vt8500_timer_interrupt()`, which clears status and invokes the event handler.
- Shutdown disables interrupts and stops the timer block.

## Dependencies
- OF mapping and IRQ helpers, Linux clocksource/clockevents, and low-level MMIO polling.
- Uses `TIMER_OF_DECLARE(vt8500, "via,vt8500-timer", ...)` for early init.

## Integration Points
- Feeds generic timekeeping and event scheduling directly from one timer block.
- Uses `IRQF_TIMER | IRQF_IRQPOLL`, suggesting tolerance for polling fallback during timer IRQ handling.

## Risks
- Read/write readiness uses loop counts derived from `loops_per_jiffy`; very early or unusual timing environments could affect robustness.
- `set_next_event()` returns `-ETIME` if the programmed alarm is too close, so callers depend on clockevents core retry behavior.
- Global singleton state means the driver is not structured for multiple timer instances.

## Test/Build Signals
- Explicit init errors for missing MMIO or IRQ DT data and for clocksource/IRQ registration failures.
- Clockevent registration uses `MIN_OSCR_DELTA * 2` as the minimum delta, reflecting hardware timing constraints that can be validated under load.
