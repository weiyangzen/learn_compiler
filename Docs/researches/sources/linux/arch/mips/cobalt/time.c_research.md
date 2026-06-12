# Research: sources/linux/arch/mips/cobalt/time.c

## Purpose
- Initializes timer hardware and empirically measures the MIPS counter frequency using the GT64111 timer.

## Important APIs and Data Structures
- `plat_time_init()` calls `setup_pit_timer()`, `gt641xx_set_base_clock()`, polls `gt641xx_timer0_state()`, and computes `mips_hpt_frequency`.
- `GT641XX_BASE_CLOCK` is fixed at 50 MHz.

## Control Flow
- The function starts the PIT, programs the bridge base clock, waits for timer edges over roughly 100 ms, samples CP0 count at start/end, and multiplies by 10 to derive the frequency.

## Dependencies
- Depends on PIT helpers, GT64120 timer support, and CP0 count accessors.

## Integration Points
- Supplies the platform `plat_time_init()` hook used by the MIPS time subsystem.

## Risks
- Frequency measurement assumes stable timer signaling and bridge clock configuration; if the timer state never toggles, boot will hang here.

## Test/Build Signals
- Boot log output of `MIPS counter frequency ...Hz` is the main runtime signal.
