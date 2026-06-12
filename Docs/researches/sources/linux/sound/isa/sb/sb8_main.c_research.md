# Research: sources/linux/sound/isa/sb/sb8_main.c

## Purpose
This file implements reusable PCM support for 8-bit Sound Blaster DSP cards and compatible chips, including SB Pro stereo rules and Jazz16 16-bit extensions. It exports the PCM creation and interrupt helpers consumed by the SB8 card driver.

## Important APIs/data structures
- Exported functions are `snd_sb8dsp_pcm()` and `snd_sb8dsp_interrupt()`.
- `snd_sb8_playback_ops` and `snd_sb8_capture_ops` implement PCM open/close/prepare/trigger/pointer.
- `snd_sb8_playback` and `snd_sb8_capture` describe base PCM hardware capabilities.
- Rate constraints use `struct snd_ratnum clock`, `hw_constraints_clock`, and SB Pro stereo-specific rules.

## Control flow
Open enforces one PCM owner through `SB_OPEN_PCM`, assigns playback or capture runtime hardware, then adjusts capabilities for Jazz16, SB Pro, SB 2.01+, and large DMA cases. Prepare chooses DSP transfer command variants by hardware type, rate, format, and channel count; configures speaker, mixer stereo/filter bits, sample-rate divisors, block size, and ISA DMA. Trigger starts or stops the selected DSP command path. Interrupt handling acknowledges the 8-bit DSP interrupt, restarts single-cycle transfers when needed, and reports elapsed periods for the active stream.

## Dependencies
The file depends on low-level SB DSP commands from `sb_common.c`, mixer access from `sb_mixer.c`, ISA DMA helpers, ALSA PCM constraints, and `struct snd_sb` mode fields. `sb8.c` registers the exported interrupt and creates the PCM device.

## Integration points
`snd_sb8dsp_pcm()` creates a half-duplex `SB8 DSP` PCM with one playback and one capture stream. It also exports the SB8 MIDI symbols from `sb8_midi.c` from this compilation unit. SB Pro stereo mode integrates with mixer register programming, while Jazz16 integrates 16-bit DMA and format support through the same SB8 framework.

## Risks
The file contains several legacy hardware quirks: high-speed mode requires DSP reset on stop, stereo mode only supports specific effective rates, and mixer filter state is temporarily stored in `chip->force_mode16`. `chip->mode` is a single active-mode selector in the interrupt path, so duplex is not supported here. Comments also flag lack of access to original old SB8 hardware.

## Test/build signals
Expected runtime signals are a half-duplex `SB8 DSP` PCM, constrained rates derived from the 1 MHz SB clock, stereo rate limits on SB Pro, and correct period interrupts for playback or capture. Build signals include exported `snd_sb8dsp_pcm` and `snd_sb8dsp_interrupt` symbols.
