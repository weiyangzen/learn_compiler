# Research: sources/linux/sound/pci/cs46xx/cs46xx_lib.c

## Purpose

This file is the main CS46xx ALSA PCI driver implementation for chip setup, firmware loading, AC97 access, PCM playback/capture, mixer controls, MIDI, gameport, procfs, power management, amplifier quirks, and device creation. When `CONFIG_SND_CS46XX_NEW_DSP` is enabled, it delegates DSP graph construction and runtime operations to the SPOS code while still owning ALSA-facing behavior.

## Important APIs/Data Structures

- MMIO helpers from `cs46xx_lib.h`, especially `snd_cs46xx_poke()`, `snd_cs46xx_peek()`, `snd_cs46xx_pokeBA0()`, and `snd_cs46xx_peekBA0()`, are used throughout for BA0/BA1 register access.
- AC97 callbacks are implemented by `snd_cs46xx_ac97_read()` and `snd_cs46xx_ac97_write()`, wrapping lower-level `snd_cs46xx_codec_read()` and `snd_cs46xx_codec_write()`.
- Firmware paths split by configuration: new-DSP builds request `cs46xx/cwc4630`, `cwcasync`, `cwcsnoop`, `cwcbinhack`, and `cwcdma`; old-DSP builds request `cs46xx/ba1`.
- ALSA PCM operations are provided by static `snd_pcm_ops` tables for playback, capture, indirect buffers, and new-DSP rear/center-LFE/IEC958 playback.
- Mixer controls are declared in `snd_cs46xx_controls[]`, with new-DSP controls for SPDIF, ADC/DAC capture switches, IEC958 channel status, and DAC volume.
- `struct cs_card_type` maps subsystem IDs to card-specific init/amplifier/active/mixer hooks.
- Public entry points include `snd_cs46xx_create()`, `snd_cs46xx_start_dsp()`, `snd_cs46xx_pcm()`, optional `snd_cs46xx_pcm_rear()`, `snd_cs46xx_pcm_center_lfe()`, `snd_cs46xx_pcm_iec958()`, `snd_cs46xx_mixer()`, `snd_cs46xx_midi()`, and `snd_cs46xx_gameport()`.

## Control Flow

Device setup starts in `snd_cs46xx_create()`: enable PCI, request/remap regions, select quirks, request IRQ, allocate `dsp_spos_instance` for new DSP builds, initialize the chip, create proc entries, and prepare suspend storage. `snd_cs46xx_start_dsp()` resets the DSP, loads firmware modules or the old image, initializes SCB/task state for new DSP, sets sample rates, starts the DSP processor, and enables stream interrupts.

PCM open allocates a small hardware buffer and per-stream private state. `hw_params` chooses direct hardware-buffer operation when period count equals `CS46XX_FRAGS`, otherwise indirect copy callbacks are used. New-DSP playback creates or recreates a DSP PCM channel for the requested rate and sets the DSP period. Trigger start links/unmutes a DSP PCM channel; trigger stop mutes/unlinks it. Capture uses BA1 capture registers and, in new-DSP builds, updates the DSP output-stream period.

The interrupt handler clears BA0 interrupt state, dispatches PCM period notifications from either fixed old-DSP bits or new-DSP per-channel masks, services MIDI RX/TX, then writes end-of-interrupt. Mixer control callbacks either write BA1 volume registers directly or call SPOS helpers for DAC/SPDIF/capture graph changes. Suspend stops hardware after saving selected registers; resume reinitializes the chip, reloads DSP state, restores registers, restarts interrupts, and restores amplifier state.

## Dependencies

The file depends on Linux PCI, firmware, interrupt, PM, gameport, mutex, slab/vmalloc, and I/O APIs; ALSA core, control, info, PCM, rawmidi, and AC97 APIs; and local headers `cs46xx.h`, `cs46xx_lib.h`, and `dsp_spos.h`. New-DSP code depends on the SPOS functions declared in `cs46xx_lib.h` and on firmware files being available under `cs46xx/`.

## Integration Points

This is the bridge between ALSA and hardware. It integrates with ALSA cards through PCM, mixer, rawmidi, proc, and PM registrations; with PCI through resource mapping, IRQs, and device power transitions; with `dsp_spos.c` through module loading, SCB/channel creation, SPDIF/capture toggles, volume updates, and resume; and with AC97 codecs through bus operations and card-specific amplifier hooks.

## Risks

- Hardware register sequencing is timing-sensitive, with many `udelay()`/`msleep()` polls around AC97, FIFO, PLL, and DSP startup.
- The new-DSP and old-DSP paths differ substantially; regressions can hide behind config-specific branches.
- Direct/indirect PCM operation switches `substream->ops` during `hw_params`, so buffer and period assumptions must remain consistent.
- IRQ handling walks DSP channel arrays and assumes `private_data` and unlink state are coherent under concurrent close/trigger operations.
- Firmware parsing has sanity checks, but malformed or missing firmware prevents device startup.
- Card-specific EAPD, Hercules, and ThinkPad CLKRUN quirks write non-generic registers and are hard to validate without matching hardware.

## Test/Build Signals

Build both configurations if possible: with and without `CONFIG_SND_CS46XX_NEW_DSP`, plus `CONFIG_PM_SLEEP`, `CONFIG_SND_PROC_FS`, and reachable `CONFIG_GAMEPORT` for optional code. Runtime signals include successful firmware request, codec detection, `snd_cs46xx_start_dsp()` completion, PCM playback/capture at multiple formats and period counts, MIDI duplex operation, mixer/SPDIF toggles, clean interrupts, proc region reads, and suspend/resume restoration.
