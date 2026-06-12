# Research: sources/linux/sound/isa/sb/sb8_midi.c

## Purpose
This file implements the raw MIDI interface for Sound Blaster 8-bit DSP MIDI modes. It supports input, output, timer-driven transmit retry, and full-duplex UART mode for DSP version 2.0 and later.

## Important APIs/data structures
- Exported entry points are `snd_sb8dsp_midi()` and `snd_sb8dsp_midi_interrupt()`.
- `snd_sb8dsp_midi_input` and `snd_sb8dsp_midi_output` are the rawmidi ops tables.
- `chip->open` carries MIDI input/output and trigger flags.
- `chip->midi_timer` retries output when the DSP transmit path is not ready.

## Control flow
Open validates that no incompatible PCM or MIDI side already owns the DSP, stores the relevant substream, resets the DSP when needed, and enables UART IRQ mode for SB 2.0+. Input trigger toggles interrupt-driven input mode. Output trigger starts a timer and immediately attempts to drain the rawmidi transmit buffer. Interrupt handling reads up to 64 available bytes and delivers them to ALSA rawmidi when input is triggered. Close clears flags, deletes the timer for output, and resets the DSP when the last MIDI side closes.

## Dependencies
The code depends on SB port macros, `snd_sbdsp_reset()`, `snd_sbdsp_command()`, rawmidi helpers, Linux timers, and `struct snd_sb` locks and substream fields. It is instantiated by `sb8.c` and exported through `sb8_main.c`.

## Integration points
`snd_sb8dsp_midi()` creates the `SB8 MIDI` rawmidi device and stores it in `chip->rmidi`. The shared SB8 card IRQ handler calls `snd_sb8dsp_midi_interrupt()` when PCM is not open. DSP 2.0+ cards expose `SNDRV_RAWMIDI_INFO_DUPLEX`.

## Risks
Output readiness is checked by short busy loops and timer retries, so slow hardware can delay transmission. The open-state mask differs between old DSP MIDI command mode and UART IRQ mode. Interrupt handling acknowledges stale interrupts by reading `DATA_AVAIL` when no rawmidi device exists. Timer lifetime must remain synchronized with output close.

## Test/build signals
Runtime signals include creation of `SB8 MIDI`, duplex capability on DSP 2.0 or later, successful receive callbacks under input trigger, and timer-driven output progress without PCM open. Build signals are the rawmidi ops and exported functions.
