# Research: sources/linux/drivers/clocksource/timer-fttmr010.c

## Purpose
- Supports Faraday FTTMR010-derived timer blocks across several SoC families, using timer 2 as the clocksource/sched_clock and timer 1 as the clockevent.
- Adapts to both generic up-counting hardware and Aspeed-style down-counting variants, including AST2600-specific interrupt-clear behavior.

## Important APIs and Data Structures
- `struct fttmr010` stores the mapped base, tick rate, SoC mode flags, enable-bit encoding, shutdown callback, event device, and optional ARM delay timer.
- Global `local_fttmr` is the singleton backing fast sched_clock and delay reads.
- Core helpers are `fttmr010_common_init()`, `fttmr010_timer_set_next_event()`, the up/down sched_clock readers, and the generic versus Aspeed shutdown/IRQ handlers.

## Control Flow
- `fttmr010_common_init()` enables `PCLK`, allocates/maps the timer block, parses the IRQ, selects generic versus Aspeed control bit encodings, and programs timer 2 as the free-running source.
- It registers the clocksource with either `clocksource_mmio_readl_up()` or `clocksource_mmio_readl_down()` depending on variant, installs the matching sched_clock reader, and then sets up timer 1 as a periodic/one-shot clockevent.
- Variant wrappers (`fttmr010_timer_init()`, `aspeed_timer_init()`, `ast2600_timer_init()`) only choose the `is_aspeed`/`is_ast2600` mode flags before entering the common logic.

## Dependencies
- Depends on OF mapping/IRQ/clock helpers, sched_clock, optional ARM delay-timer registration, and the generic MMIO clocksource helper.
- The hardware contract differs materially between generic Faraday-style parts and Aspeed parts, especially around counting direction and interrupt semantics.

## Integration Points
- Bound through six `TIMER_OF_DECLARE()` entries covering Faraday, Gemini, Moxart, and three Aspeed compatibles.
- Exposes a clocksource named `FTTMR010-TIMER2`, a sched_clock reader, a periodic/one-shot clockevent named `FTTMR010-TIMER1`, and optionally a delay timer on ARM.

## Risks
- Singleton `local_fttmr` means the file assumes one active timer provider for sched_clock and delay loops.
- Up-counting versus down-counting behavior changes both source reads and event programming rules; mixing them up would silently corrupt time.
- AST2600 needs a dedicated control-clear register and distinct IRQ acknowledgment, so variant selection must be exact.

## Test/Build Signals
- Build-time signals are the multiple `TIMER_OF_DECLARE()` hooks and the `CONFIG_ARM`-guarded delay timer path.
- Runtime diagnostics cover missing `PCLK`, enable failure, mapping failure, IRQ parsing failure, and IRQ request failure.
- Successful bring-up should reveal whether the variant registered an up-counting or down-counting MMIO clocksource based on the chosen compatible.
