# Research: sources/linux/sound/isa/es18xx.c

## Purpose

`es18xx.c` is the ALSA ISA/ISA-PnP driver for ESS AudioDrive ES18xx cards. It detects ES1868/ES1869/ES1878/ES1879-style chips, programs DSP, mixer, PCM, MIDI, OPL3, and power-management registers, and registers the ALSA card devices exposed by the chip.

## Important APIs/Data Structures

- `struct snd_es18xx` is the per-card state: I/O ports, IRQ/DMA channels, chip version/capability flags, active stream mask, PCM substreams, rawmidi handle, mixer controls, locks, and optional PnP devices.
- Low-level register helpers include `snd_es18xx_dsp_command()`, `snd_es18xx_dsp_get_byte()`, `snd_es18xx_write()`, `snd_es18xx_read()`, `snd_es18xx_bits()`, and mixer/config-port variants.
- PCM entry points are collected in `snd_es18xx_playback_ops` and `snd_es18xx_capture_ops`; preparation and trigger work is split between Audio1 playback/capture and Audio2 playback helpers.
- Mixer controls are described by `snd_kcontrol_new` arrays such as `snd_es18xx_base_controls`, `snd_es18xx_pcm1_controls`, `snd_es18xx_pcm2_controls`, `snd_es18xx_spatializer_controls`, and hardware-volume controls.
- Probe/registration APIs include ISA driver callbacks, PnP BIOS/card callbacks, `snd_es18xx_card_new()`, `snd_audiodrive_probe()`, and module init/exit functions.

## Control Flow

Module parameters select card index/id, enable flags, PnP use, ports, IRQ, and DMA channels. The ISA path validates or auto-probes resources, creates an ALSA card, allocates `struct snd_es18xx`, identifies the chip via DSP reset/version probes, initializes chip registers, requests IRQ/DMA/resources, and then creates PCM, mixer, MPU-401, and OPL3 devices.

PCM open installs hardware constraints based on old/new clock programming and duplex limitations. `hw_params()` stores DMA shift information; `prepare()` programs ESS format, count, and rate registers; `trigger()` starts or stops the appropriate DAC/ADC engine and updates the active-channel mask. The interrupt handler decodes Audio1, Audio2, hardware-volume, and MPU interrupt sources and calls `snd_pcm_period_elapsed()` or control notifications.

Mixer control callbacks read and update ESS mixer or control registers under `mixer_lock`/`reg_lock`. Optional controls are added according to chip capability flags found during identification.

## Dependencies

- Linux ISA, PnP, I/O port, delay, DMA, and PM infrastructure.
- ALSA core, PCM, control, MPU-401, OPL3, and initval helpers.
- Legacy resource auto-detection through `SNDRV_LEGACY_FIND_FREE_IRQ` and `SNDRV_LEGACY_FIND_FREE_DMA`.
- Optional `CONFIG_PNP` and `CONFIG_PM` sections change probe and suspend/resume behavior.

## Integration Points

- Registers as both a legacy ISA driver and, when configured, PnP/PnP-card drivers for AudioDrive IDs.
- Exposes ALSA PCM devices for ESS playback/capture engines, a mixer tree, optional MPU-401 raw MIDI, and optional OPL3 timer/hwdep devices.
- Uses ALSA card private data for suspend/resume and interrupt synchronization.
- Hardware-volume IRQs notify ALSA controls rather than routing through normal PCM period handling.

## Risks

- The file contains chip-specific duplex restrictions: some chips require shared capture/playback rates or mono-only duplex, so generic PCM changes can break older ES1868 behavior.
- Register access is timing-sensitive and protected by spinlocks; moving delays or lock scopes can introduce lost DSP commands or mixed register writes.
- Several known hardware issues are documented in comments, including pops on trigger and unreliable 16-bit DMA on some paths.
- ISA/PnP resource setup has many failure exits; leaked resources or partially registered devices are likely regression points.
- Audio2 playback and Audio1 capture are mutually constrained on ES1869-class chips, so active-mask accounting must stay consistent.

## Test/Build Signals

- Build with `CONFIG_SND_ES18XX`, plus `CONFIG_PNP` and `CONFIG_PM` variants, to cover all conditional paths.
- Runtime probe logs should identify the ESS chip and fail cleanly on invalid ports/IRQs/DMAs.
- ALSA PCM tests should cover playback, capture, duplex, period interrupts, and Audio2 playback where supported.
- Mixer tests should verify optional controls only appear for matching capability flags and that hardware-volume IRQ notifications update controls.
