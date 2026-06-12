# Research: sources/linux/sound/isa/gus/gus_timer.c

## Purpose

`gus_timer.c` exposes the GF1 chip's two AdLib-like hardware timers as ALSA card timers. Timer 1 has 80 microsecond resolution and timer 2 has 320 microsecond resolution.

## Important APIs/Data Structures

- `snd_gf1_timers_init()` creates the two ALSA timers and installs GF1 timer interrupt callbacks.
- `snd_gf1_timers_done()` removes timers and restores default interrupt handlers.
- `snd_gf1_timers_resume()` reinstalls handlers and restarts timers that were enabled before suspend.
- `snd_gf1_timer1` and `snd_gf1_timer2` describe timer hardware callbacks, resolution, and tick range.
- Start/stop helpers program GF1 timer count and Sound Blaster control registers.

## Control Flow

Initialization creates a `SNDRV_TIMER_CLASS_CARD` timer at `timer_dev` and a second timer at `timer_dev + 1`. Each timer stores `gus` as private data and uses hardware-specific start/stop callbacks. Starting a timer writes `256 - ticks` to the matching GF1 timer register, sets the corresponding enable bit in `timer_enabled`, writes the Sound Blaster control register, and starts the AdLib timer. Interrupt callbacks call `snd_timer_interrupt()` with the current stick count.

## Dependencies

- Uses ALSA timer APIs and GF1 register I/O helpers.
- Timer interrupts are dispatched by `gus_irq.c` through handlers installed in `gus->gf1.interrupt_handler_timer1/2`.
- `reg_lock` protects timer register programming.

## Integration Points

- `snd_gus_initialize()` initializes timers for board drivers.
- `snd_gus_suspend()`/`snd_gus_resume()` use timer done/resume behavior indirectly through shared GF1 lifecycle.
- ALSA clients see the timers as card timers, not as PCM-specific timers.

## Risks

- Comments in timer start/stop functions mention timer 2 in timer 1 paths and "timer #1" in timer 2 stop; these are comment inconsistencies, but the register writes differ correctly.
- `timer_enabled` is shared state for both timers and must be updated under `reg_lock`.
- Resume restarts only timers whose enable bits remain set, so suspend paths must preserve that state intentionally.

## Test/Build Signals

- ALSA timer enumeration should show "GF1 timer #1" and "GF1 timer #2".
- Timer interrupt tests should confirm expected 80us and 320us base resolutions.
- Suspend/resume should restore active timer callbacks without duplicate timer creation.
