# Research: sources/linux/drivers/clocksource/timer-atmel-tcb.c

## Purpose
- Reuses an Atmel Timer Counter Block as a higher-resolution clocksource and optional clockevent source.
- Supports both older 16-bit dual-channel chaining and newer native 32-bit counter variants.

## Important APIs and Data Structures
- `clksrc` is a global clocksource whose read callback switches between `tc_get_cycles()` and `tc_get_cycles32()` depending on detected counter width.
- `struct tc_clkevt_device` wraps the embedded clockevent, backing clock, rate, and register base for channel 2 event use.
- `struct atmel_tcb_config` matched from the parent compatible chooses counter width and optional generic-clock behavior.

## Control Flow
- `tcb_clksrc_init()` runs once, maps the parent TCB block, acquires per-channel clocks plus `slow_clk`, determines the best divisor that stays above roughly 5 MHz, and names the devices after the parent node.
- For 16-bit hardware it chains channel 0 into channel 1 to synthesize a 32-bit free-running source; for 32-bit hardware it uses channel 0 directly.
- After source registration it optionally wires channel 2 as a periodic/one-shot clockevent and then installs sched_clock and a delay timer.

## Dependencies
- Depends on OF address/IRQ/clock helpers, Atmel TCB register definitions from `soc/at91/atmel_tcb.h`, sched_clock, syscore-like suspend/resume callbacks, and optional `CONFIG_GENERIC_CLOCKEVENTS`.
- Uses both master clocks and the slow clock depending on counter width and desired event behavior.

## Integration Points
- Bound through `TIMER_OF_DECLARE(atmel_tcb_clksrc, "atmel,tcb-timer", tcb_clksrc_init)`.
- Integrates with delay-loop calibration via `register_current_timer_delay()` and with the clocksource core through explicit suspend/resume methods that snapshot/restores channel registers.
- The clockevent path is optional at build time and uses channel 2 only.

## Risks
- Initialization is deliberately singleton-style (`if (tcaddr) return 0`), so only the first compatible node can become the system timer provider.
- Variant handling is nontrivial: 16-bit, 32-bit, and `has_gclk` parts differ in divisor choice, chaining, and event clock source.
- Suspend/resume state restoration caches per-channel control registers, so incomplete restoration would affect both timekeeping and any reused channels.

## Test/Build Signals
- Build-time signals are the `TIMER_OF_DECLARE()` entry and the `CONFIG_GENERIC_CLOCKEVENTS` conditional around the event path.
- Runtime diagnostics are mostly debug-level, but IRQ acquisition and clock enable failures are fatal.
- Successful bring-up should show a named clocksource derived from the parent node and, when enabled, a `tc_clkevt` IRQ handler for channel 2.
