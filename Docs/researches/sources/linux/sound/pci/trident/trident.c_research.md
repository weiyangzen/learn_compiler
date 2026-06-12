# Research: sources/linux/sound/pci/trident/trident.c

## Purpose

This file is the module and PCI probe wrapper for the ALSA Trident 4DWave DX/NX and SiS SI7018 driver. It defines module parameters and PCI IDs, allocates the ALSA card, delegates hardware initialization to `snd_trident_create()`, creates the appropriate PCM/MIDI/gameport devices for each chip variant, and registers the card.

## Important APIs/data structures

- Module parameters `index`, `id`, `enable`, `pcm_channels`, and `wavetable_size` configure ALSA card slots, number of PCM hardware channels, and maximum wavetable synth memory.
- `snd_trident_ids` matches Trident 4DWave DX, Trident 4DWave NX, and SiS 7018 PCI devices.
- `snd_trident_probe()` is the PCI probe callback and the only substantive function in this file.
- Shared driver state is `struct snd_trident`, allocated as the ALSA card private data and defined in `trident.h`.

## Control flow

`snd_trident_probe()` uses a static card index to enforce `SNDRV_CARDS` and per-slot `enable`. It allocates a managed ALSA card, retrieves its private `struct snd_trident`, and calls `snd_trident_create()` with the requested PCM channel count, a PCM S/PDIF device number choice, and wavetable size.

After hardware creation, it selects the ALSA driver name from `trident->device`, builds short and long names, creates the main PCM device, creates foldback PCM only for DX/NX, creates S/PDIF PCM for NX and SI7018, creates integrated MPU-401 MIDI only for non-SI7018 devices, attempts gameport creation, registers the card, stores PCI driver data, and advances the static device slot.

The `pci_driver` structure binds the ID table and probe callback, and conditionally publishes `snd_trident_pm` when `CONFIG_PM_SLEEP` is enabled.

## Dependencies

This file depends on ALSA core card allocation/registration, ALSA MPU-401 UART helpers, Linux PCI module registration, and declarations from `trident.h`. It depends on `trident_main.c` for `snd_trident_create()`, `snd_trident_pcm()`, `snd_trident_foldback_pcm()`, `snd_trident_spdif_pcm()`, `snd_trident_create_gameport()`, and PM ops.

## Integration points

- `module_pci_driver(trident_driver)` registers this driver with the PCI subsystem.
- Main PCM, foldback PCM, S/PDIF PCM, MIDI, gameport, mixer, proc, and chip initialization are all delegated into the shared Trident implementation through the `struct snd_trident` contract.
- The `pcm_spdif_device` argument passed into `snd_trident_create()` coordinates mixer IEC958 control device numbers with later S/PDIF PCM creation.
- `pci_set_drvdata()` stores the ALSA card for PM and cleanup paths.

## Risks

- The static `dev` counter is incremented only after successful registration or disabled slots; repeated probe failure can retry the same parameter slot.
- Gameport creation errors are ignored, so gameport absence is nonfatal and must be diagnosed separately from card probe success.
- The S/PDIF hardware descriptor selection in lower layers depends on the device type passed here and the `pcm_spdif_device` numbering.
- Non-SI7018 devices get MIDI creation; SI7018 does not, so shared code changes must preserve variant-specific feature exposure.

## Test/build signals

- Build success requires all declarations in `trident.h` to resolve against the composite module objects.
- Probe success signals include `snd_trident_create()`, main PCM creation, variant-specific foldback/S/PDIF creation, optional MIDI creation, card registration, and correct longname with I/O port and IRQ.
- Variant coverage should test DX, NX, and SI7018 paths because they create different ALSA devices.
- Failure signals include disabled card slot, exceeding `SNDRV_CARDS`, hardware creation failure, PCM creation failure, MIDI failure on DX/NX, and card registration failure.
