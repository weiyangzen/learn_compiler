# Research: sources/linux/sound/isa/gus/gusclassic.c

## Purpose

`gusclassic.c` is the ALSA ISA driver for Gravis UltraSound Classic and compatible plain GF1 cards. It selects legacy resources, detects a basic GF1 chip, initializes shared GUS services, and registers mixer, PCM, and optional raw MIDI devices.

## Important APIs/Data Structures

- Module parameters cover card identity, enable flag, port, IRQ, DMA1/DMA2, joystick DAC, active GF1 channels, and reserved PCM channels.
- `snd_gusclassic_create()` auto-selects legacy IRQ/DMA/port resources and calls `snd_gus_create()`.
- `snd_gusclassic_detect()` performs a GF1 reset-register probe.
- `snd_gusclassic_probe()` builds the ALSA card and registers devices.
- ISA callbacks include match/probe and optional PM suspend/resume.

## Control Flow

The match callback checks the enable flag. Probe creates an ALSA card, normalizes `pcm_channels` to at least two, creates the shared GF1 card state with auto-detected resources if needed, resets and verifies the GF1 chip, sets joystick DAC state, and calls `snd_gus_initialize()`. It rejects MAX or ESS/GUS Extreme variants, then creates the GF1 mixer, synth PCM, and rawmidi unless the card is ACE-like, appends resource details to the long name, and registers the card.

## Dependencies

- Uses Linux ISA and legacy resource helpers.
- Depends on shared GUS core APIs from `snd-gus-lib`.
- Uses ALSA core card registration and initval module parameters.

## Integration Points

- Registers as ISA driver `gusclassic`.
- Shares all GF1 services through `gus_main.c`, `gus_pcm.c`, `gus_mixer.c`, and `gus_uart.c`.
- PM hooks call `snd_gus_suspend()` and `snd_gus_resume()` on the card private GF1 state.

## Risks

- Auto-probing writes reset registers on candidate ports, so it must stay limited to documented legacy ports.
- The driver rejects hardware that shared initialization flags as MAX or ESS; incorrect feature detection can hide valid cards.
- Raw MIDI is skipped for ACE-like cards; changing `ace_flag` semantics affects visible devices.
- Minimum PCM channel normalization prevents invalid config but may surprise users who request fewer channels.

## Test/Build Signals

- Build `CONFIG_SND_GUSCLASSIC`.
- Probe should find configured or auto-selected resources and report long name with IRQ/DMA details.
- Runtime checks should cover GF1 PCM playback, mixer controls, raw MIDI, and suspend/resume.
