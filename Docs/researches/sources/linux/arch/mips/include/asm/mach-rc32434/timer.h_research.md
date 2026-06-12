# Research: sources/linux/arch/mips/include/asm/mach-rc32434/timer.h

## Purpose
This header describes the RC32434 timer block layout and its register bit encodings. It gives the platform timer driver a strongly named view of the counter, compare, and RTC registers.

## Important APIs/data structures
- `TIMER0_BASE_ADDR`, `TIMER_COUNT`: fixed timer-bank placement and number of timer counters.
- `struct timer_counter`: layout for a single counter with `count`, `compare`, and `ctc`.
- `struct timer`: layout for the full block with three counters plus realtime counter registers.
- Control bit macros such as `RC32434_CTC_EN_BIT`, `RC32434_CTC_TO_BIT`, `RC32434_RTC_*`, `RC32434_RCOUNT_*`, `RC32434_RCOMP_*`.
- `RC32434_RTC_MSK(x)`: bitmask helper built on `BIT_TO_MASK()` from `rb.h`.

## Control flow
The header itself is declarative. Typical usage flow in timer code is:
1. Cast the MMIO base to `struct timer *`.
2. Read/write `tim[i].count`, `compare`, and `ctc` for periodic or one-shot timers.
3. Program `rcount`, `rcompare`, and `rtc` for RTC behavior using the mask/bit macros.

## Dependencies
- Includes `<asm/mach-rc32434/rb.h>` for `BIT_TO_MASK` and shared low-level platform definitions.
- Depends on `u32` being available from prior kernel includes.

## Integration points
- RC32434 clockevent/clocksource code uses the struct layout and bit definitions.
- Board support code can map `TIMER0_BASE_ADDR` and hand the resulting pointer to timer routines.

## Risks
- The struct layout assumes the hardware register spacing exactly matches the packed C representation.
- The comments reference "use CTC_/RCOUNT_/RCOMPARE_/RTC_" conventions, but those symbolic names are not defined here, so interpretation depends on driver-side discipline.
- Register widths are fixed at 32 bits; any hardware revision drift would break silently.

## Test/build signals
- Build signal is successful compilation of timer driver code including this layout.
- Runtime signals include working periodic interrupts, accurate compare behavior, and correct RTC timeout/status handling on RC32434 hardware.
