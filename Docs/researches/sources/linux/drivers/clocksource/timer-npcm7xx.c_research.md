# Research: sources/linux/drivers/clocksource/timer-npcm7xx.c

## Purpose
This driver uses NPCM timer1 as a down-counting clocksource and timer0 as the periodic/oneshot clockevent.

## Important APIs/Data Structures
A single static `timer_of npcm7xx_to` holds the shared base, clock, IRQ, and clockevent state. Core registration APIs are `timer_of_init()`, `clocksource_mmio_init()`, `clockevents_config_and_register()`, and `TIMER_OF_DECLARE()`.

## Control Flow
`npcm7xx_timer_init()` initializes `timer_of`, adjusts the effective input rate for the fixed prescale, optionally enables a second clock, then calls `npcm7xx_clocksource_init()` and `npcm7xx_clockevents_init()`. The event-side callbacks update timer0 mode and count registers, while timer1 is loaded to max and started as the free-running source.

## Dependencies
The file depends on `timer-of`, OF clock lookup, MMIO, and generic timekeeping support.

## Integration Points
It binds to both `"nuvoton,wpcm450-timer"` and `"nuvoton,npcm750-timer"`.

## Risks
The effective clock rate is manually divided by `PRESCALE + 1`, so any mismatch between hardware prescale assumptions and DT-described clock input will skew all timings. The implementation is also single-instance because all state is static.

## Test/Build Signals
Signals include the info log showing base and IRQ, successful timer1 clocksource registration with 24-bit down-counter semantics, and working periodic/oneshot delivery on timer0.
