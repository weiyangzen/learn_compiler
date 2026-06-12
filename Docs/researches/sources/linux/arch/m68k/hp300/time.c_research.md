# Research: sources/linux/arch/m68k/hp300/time.c

## Purpose
Implements HP300-specific periodic timer interrupt handling and clocksource support for Linux/m68k.

## Important APIs/Data Structures
- Public entry point: `hp300_sched_init`.
- Interrupt handler: `hp300_tick`.
- Clocksource reader: `hp300_read_clk`.
- Static clocksource descriptor `hp300_clk`.
- Accumulators `clk_total` and `clk_offset`.
- Hardware constants for the HP300 timer registers at `CLOCKBASE`.

## Control Flow
- `hp300_sched_init` programs timer control registers, loads the interval value, registers the level-6 timer IRQ, enables timer interrupts, and registers the clocksource at 250 kHz.
- `hp300_tick` acknowledges the interrupt, latches the timer state with `movpw`, advances `clk_total`, clears `clk_offset`, calls `legacy_timer_tick(1)` and `timer_heartbeat()`, then clears front-panel LEDs before returning `IRQ_HANDLED`.
- `hp300_read_clk` disables interrupts, reads timer MSB/LSB carefully to avoid rollover races, optionally accounts for a pending interrupt, derives elapsed ticks from `INTVAL`, and returns a monotonically increasing 32-bit based count.

## Dependencies
- Linux clocksource, IRQ, scheduler, trap, and platform headers.
- Uses low-level I/O helpers `in_8` and `out_8`, plus `timer_heartbeat()` and `blinken_leds()`.
- Includes local header `time.h` for the platform init prototype.

## Integration Points
- Bound into the HP300 machine hook table by `config_hp300`.
- Supplies both the periodic scheduler tick and a continuous clocksource to the generic Linux timekeeping code.
- Shares the LED heartbeat story with platform blinkenlight support.

## Risks
- Timer read logic depends on correct ordering around interrupt-pending state; race mistakes would create non-monotonic or jumpy time.
- `request_irq` failure is only logged, so the platform can boot without a working tick if this path fails.
- The implementation assumes the “exact clock” hardware configuration described in comments.

## Test/Build Signals
- No unit tests are present.
- Build-time integration is visible through the registered clocksource and IRQ handler symbols.
- Runtime signals include successful IRQ registration, advancing `clocksource` reads, regular scheduler ticks, and heartbeat LED activity.
