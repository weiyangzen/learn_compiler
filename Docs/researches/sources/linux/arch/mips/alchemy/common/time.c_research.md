# Research: sources/linux/arch/mips/alchemy/common/time.c

## Purpose
This file installs the preferred Alchemy timekeeping backend using the 32.768 kHz Counter1/RTC block when firmware has enabled it. It provides both a clocksource and a oneshot clockevent device and disables the CPU `wait` idle path if the platform must fall back to the generic CP0 timer.

## Important APIs/Data Structures
- `au1x_counter1_clocksource` reads `AU1000_SYS_RTCREAD`.
- `au1x_rtcmatch2_clockdev` is a oneshot clockevent device driven by the RTC match-2 interrupt.
- `alchemy_time_init()` performs capability checks, hardware initialization, clock registration, and IRQ registration.
- `plat_time_init()` is the arch hook that selects the SoC-specific RTC match interrupt line from `alchemy_m2inttab`.

## Control Flow
Initialization checks whether the counter-control register advertises both a detected 32 kHz source and enabled counters. It then waits for trim/write busy bits to clear, programs a 32.768 kHz trim, zeroes the RTC counter, registers the clocksource at 32768 Hz, configures clockevent conversion parameters, and requests the RTC match IRQ. The set-next-event callback adds the delta to the current RTC count and writes `AU1000_SYS_RTCMATCH2` after waiting for the match register to become idle. The IRQ handler immediately dispatches to the clockevent `event_handler`. If any hardware handshake times out, initialization fails and `plat_time_init()` clears `cpu_wait` because the r4k timer fallback is incompatible with low-power wait.

## Dependencies
- Linux clocksource/clockevent and interrupt frameworks.
- Alchemy SYS register accessors `alchemy_rdsys()` and `alchemy_wrsys()`.
- CPU type detection through `alchemy_get_cputype()`.

## Integration Points
This file supplies the platform timer infrastructure consumed by generic Linux timekeeping and idle code. Its success also determines whether the architecture can safely use the `wait` instruction for idle.

## Risks
- The hardware-detection bits are known to be unreliable enough that the code uses timeouts; a board can still report support but behave incorrectly.
- The oneshot event path assumes the match register busy bit is honored. If not, missed timer interrupts are possible.
- Clearing `cpu_wait` on fallback is necessary for correctness but reduces idle efficiency.

## Test/Build Signals
- Successful builds require clockevents/clocksource support and Alchemy SYS register definitions.
- Boot logs include `Alchemy clocksource installed` on the preferred path.
- Suspend/idle behavior and timer interrupt reliability are the main runtime signals.
