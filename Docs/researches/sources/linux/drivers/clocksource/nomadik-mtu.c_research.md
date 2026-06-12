# Research: sources/linux/drivers/clocksource/nomadik-mtu.c

## Purpose
- Uses the Nomadik/UX500 MTU block with timer 0 as a free-running clocksource/sched_clock and timer 1 as a periodic or one-shot clockevent source.
- Also registers the timer as a delay source for busy-wait loops.

## Important APIs and Data Structures
- Global state includes `mtu_base`, `clkevt_periodic`, `clk_prescale`, `nmdk_cycle`, and `mtu_delay_timer`.
- `nmdk_clkevt` is a statically defined `clock_event_device` with periodic and one-shot callbacks.
- Main helpers are `clocksource_mmio_init()`, `sched_clock_register()`, `register_current_timer_delay()`, and direct MTU register programming.

## Control Flow
- `nmdk_timer_of_init()` maps the block, fetches `apb_pclk` and `timclk`, parses the IRQ, and calls `nmdk_timer_init()`.
- `nmdk_timer_init()` enables clocks, chooses a prescaler based on the input rate, computes the periodic cycle, resets timer 0 as the free-running source, registers the clocksource/sched_clock, and then wires timer 1 as the interrupting event timer.
- `nmdk_clkevt_reset()` is the stateful branch point: it either restores periodic mode or re-arms the one-shot path by calling `nmdk_clkevt_next()`.

## Dependencies
- Depends on OF MMIO/IRQ/clock helpers, the generic MMIO clocksource helper, sched_clock, and the architecture delay-timer registration API.
- The implementation assumes a PrimeCell-style MTU register layout and uses raw MMIO writes directly.

## Integration Points
- Bound through `TIMER_OF_DECLARE(nomadik_mtu, "st,nomadik-mtu", nmdk_timer_of_init)`.
- Integrates with both generic timekeeping and delay-loop infrastructure.
- Exposes `mtu_0` as the clocksource and `mtu_1` as the clockevent.

## Risks
- IRQ request failure is only logged, not treated as fatal, so later clockevent registration can proceed with a broken interrupt path.
- Global state assumes a single timer block instance.
- The periodic/oneshot state machine is simple but shared through globals, which makes suspend/resume and re-entry assumptions easy to break if reused differently.

## Test/Build Signals
- Build-time signal is the single `TIMER_OF_DECLARE()` path.
- Runtime diagnostics exist for mapping, clock lookup, and IRQ parsing failures.
- Successful boot should register both a clocksource and a current-delay timer, which is a distinctive signal for this driver.
