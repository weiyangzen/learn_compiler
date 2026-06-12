# Research: sources/linux/arch/mips/dec/time.c

## Purpose
- Implements RTC persistence and timer initialization for DEC systems using DS1287-compatible clocks, optional IOASIC counters, and CP0 count measurement.

## Important APIs and Data Structures
- `read_persistent_clock64()` and `update_persistent_clock64()` provide RTC read/write integration.
- `plat_time_init()` initializes DS1287 periodic interrupts, optional IOASIC clocksource support, and `mips_hpt_frequency`.
- Uses the extra `RTC_DEC_YEAR` BBU RAM byte to recover the real year because PROM resets the visible year field.

## Control Flow
- Clock reads loop until a stable seconds sample is observed, then convert BCD if needed and synthesize a full year.
- Writes freeze the RTC, adjust only minutes and seconds, handle half-hour time-zone correction heuristics, then restore control/frequency registers in the required order.
- `plat_time_init()` sets the base DS1287 rate, optionally initializes an IOASIC clocksource, measures CP0 count over DS1287 ticks, works around the R4k count erratum when necessary, and registers the RTC-based clockevent.

## Dependencies
- Depends on CMOS/DS1287 helpers, RTC locking, optional IOASIC clocksource support, and `dec_interrupt[DEC_IRQ_RTC]`.

## Integration Points
- Supplies the DEC `plat_time_init()` hook and persistent-clock hooks used by generic timekeeping.

## Risks
- The RTC write path intentionally only updates minutes/seconds, so larger clock drift is not corrected here.
- R4k erratum handling trades off high-precision timer use against reliable clocksource behavior.

## Test/Build Signals
- Signals include sane wall-clock reads, successful RTC minute/second updates, and boot logs printing measured MIPS counter frequency.
