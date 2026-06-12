# Research: sources/linux/drivers/clocksource/mps2-timer.c

## Purpose
- Supports the ARM MPS2 timer block, using one instance as a free-running clocksource/sched_clock and another instance as a clockevent.
- Works in a first-success-wins style because each DT node can represent a homogeneous timer block and the driver only needs one source and one event device globally.

## Important APIs and Data Structures
- `struct clockevent_mps2` stores the timer register base, precomputed periodic reload value, and embedded `clock_event_device`.
- Global `sched_clock_base` is used by the fast sched_clock read path.
- Key APIs are `clocksource_mmio_init()`, `sched_clock_register()`, `request_irq()`, and `clockevents_config_and_register()`.

## Control Flow
- `mps2_timer_init()` maintains static `has_clocksource` and `has_clockevent` flags; each invocation tries to initialize the missing role and returns success once that role is filled.
- `mps2_clocksource_init()` maps registers, derives the rate from DT or a clock, disables the timer, programs it as a down-counting free runner, registers the MMIO clocksource, and installs sched_clock.
- `mps2_clockevent_init()` maps another timer, derives the rate, allocates a `clockevent_mps2`, requests the IRQ, and registers periodic and one-shot event callbacks.

## Dependencies
- Depends on OF mapping/IRQ helpers, optional clock provider access, relaxed MMIO helpers, and the generic clocksource MMIO support.
- Uses the timer's native down-counter semantics, so the clocksource path relies on `clocksource_mmio_readl_down()`.

## Integration Points
- Bound through `TIMER_OF_DECLARE(mps2_timer, "arm,mps2-timer", mps2_timer_init)`.
- Integrates only through early timer registration; there is no platform driver or PM companion.
- Publishes one clocksource named `mps2-clksrc` and one clockevent named `mps2-clkevt`.

## Risks
- Static role assignment means probe order determines which timer node becomes the source and which becomes the event device.
- The clockevent uses `cpu_possible_mask` even though the hardware instance is global, so SMP semantics rely on platform assumptions rather than explicit per-CPU hardware.
- Cleanup after partial init is conventional but not exhaustive once registration succeeds.

## Test/Build Signals
- Build-time signal is the single `TIMER_OF_DECLARE()` path.
- Runtime warnings/errors cover missing clocks, mapping failures, IRQ request failures, and spurious interrupts.
- A correct boot should show exactly one successful clocksource init and one successful clockevent init even if multiple compatible timer nodes exist.
