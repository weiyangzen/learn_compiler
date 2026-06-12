# Research: sources/linux/sound/pci/emu10k1/timer.c

## Purpose
`timer.c` exposes the EMU10K1 interval timer as an ALSA card timer. It programs the hardware timer rate, enables/disables interval timer interrupts, and reports timer resolution based on the card's active word clock.

## Important APIs and Data Structures
- Public constructor: `snd_emu10k1_timer(struct snd_emu10k1 *emu, int device)`.
- ALSA timer callbacks: `snd_emu10k1_timer_start()`, `snd_emu10k1_timer_stop()`, `snd_emu10k1_timer_c_resolution()`, and `snd_emu10k1_timer_precise_resolution()`.
- Hardware descriptor: `snd_emu10k1_timer_hw`, with `SNDRV_TIMER_HW_AUTO`, 1024 ticks, and callback pointers.
- Runtime state is stored in `emu->timer`, and `snd_timer_chip(timer)` returns `struct snd_emu10k1`.

## Control Flow
`snd_emu10k1_timer()` creates a card-class ALSA timer with `snd_timer_new()`, names it `"EMU10K1 timer"`, attaches `emu` as private data, copies the hardware descriptor, and stores the timer pointer on `emu`.

Starting the timer computes `timer->sticks - 1`, clamps it to a minimum of 5 hardware ticks, enables `INTE_INTERVALTIMERENB`, and writes the low timer-rate bits to the `TIMER` I/O register. Stopping disables the interval timer interrupt. Resolution callbacks report either 44.1 kHz or 48 kHz derived sample-tick timing; E-MU models use `emu->emu1010.word_clock`, while other cards assume 48 kHz.

## Dependencies
This file depends on ALSA timer core, EMU register and interrupt-enable definitions from `<sound/emu10k1.h>`, and the top-level IRQ handler in `irq.c`, which calls `snd_timer_interrupt()` when `IPR_INTERVALTIMER` arrives.

## Integration Points
The EMU card setup calls `snd_emu10k1_timer()` to register the timer device. `irq.c` integrates the hardware interrupt with ALSA timer accounting through `emu->timer->sticks`. EMU1010 clock management in `io.c` affects reported resolution through `emu->emu1010.word_clock`.

## Risks
The timer rate is sample-clock based, so an incorrect word clock produces wrong timing. The minimum delay clamp prevents too-small hardware values but means very short requested intervals are rounded. If `emu->timer` is cleared while interrupts remain enabled, the IRQ handler disables the interval timer source, but missed lifetime ordering can still lose timer events.

## Test and Build Signals
Build coverage is part of the EMU10K1 driver with ALSA timer support. Runtime signals include the presence of an `"EMU10K1 timer"` card timer and recurring ALSA timer callbacks while active. Resolution should report 1/44100 on E-MU cards clocked at 44.1 kHz and 1/48000 on standard cards or 48 kHz E-MU mode.
