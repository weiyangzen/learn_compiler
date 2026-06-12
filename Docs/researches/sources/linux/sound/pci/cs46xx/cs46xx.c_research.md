# Research: sources/linux/sound/pci/cs46xx/cs46xx.c

## Purpose

`cs46xx.c` is the PCI module entry and card-construction wrapper for the Cirrus Logic Sound Fusion CS46xx ALSA driver. It owns module metadata and parameters, the PCI ID table, probe sequencing, card naming, registration, and binding of power-management ops declared elsewhere.

## Important APIs and Data Structures

- Module parameters expose per-card `index`, `id`, `enable`, `external_amp`, `thinkpad`, and `mmap_valid` settings.
- `snd_cs46xx_ids` matches Cirrus PCI device IDs `0x6001`, `0x6003`, and `0x6004`.
- `snd_card_cs46xx_probe` is the probe callback used by the local `pci_driver`.
- `cs46xx_driver` provides `.name`, `.id_table`, `.probe`, and conditional `.driver.pm`.
- The file consumes the public CS46xx interface from `cs46xx.h`: `snd_cs46xx_create`, PCM creation functions, mixer/MIDI/gameport setup, `snd_cs46xx_start_dsp`, and `snd_cs46xx_pm`.

## Control Flow

On PCI probe, the driver checks the static device index against `SNDRV_CARDS` and skips disabled slots. It allocates a managed ALSA card with enough private storage for `struct snd_cs46xx`, calls `snd_cs46xx_create` with external amplifier and ThinkPad options, restores `card->private_data` to the local `chip` pointer, stores the OSS mmap-valid setting, and creates the primary PCM device.

When `CONFIG_SND_CS46XX_NEW_DSP` is enabled, probe also creates rear, IEC958, and possibly center/LFE PCM devices depending on the AC97 codec count. Mixer creation is called with SPDIF device index `2`, MIDI is created at device `0`, the DSP is started, and gameport setup is attempted. Card driver, shortname, and longname strings are filled before `snd_card_register`.

Failure at any setup step jumps to the common error path, frees the card, and returns the error. Success stores the ALSA card in PCI drvdata and advances the static card index. Module registration is performed by `module_pci_driver(cs46xx_driver)`.

## Dependencies

The file depends on Linux PCI/module/init support and ALSA core/initval support. Its direct local dependency is `cs46xx.h`, which supplies the private structure and setup prototypes. Conditional control flow depends on `CONFIG_SND_CS46XX_NEW_DSP` and `CONFIG_PM_SLEEP`.

## Integration Points

This file is the bridge between the PCI core and the CS46xx implementation behind `cs46xx.h`. It determines the order in which create, PCM, mixer, MIDI, DSP start, and gameport routines are called. It also provides user-visible module parameters that are passed into lower-level initialization through `snd_cs46xx_create` or stored on `chip`.

## Risks

- Probe sequencing is strict: a failure in any optional-looking subsystem after card allocation aborts the entire card registration.
- The file assigns `chip = card->private_data` before `snd_cs46xx_create`, then writes `card->private_data = chip` again after create. This assumes lower-level creation does not replace the private object permanently.
- New-DSP conditional paths change the number and meaning of PCM devices; mixer creation is still passed SPDIF device index `2`.
- The static `dev` counter is shared across probes and advances only on disabled or successful devices, matching traditional ALSA multi-card parameter behavior but making probe ordering visible to module parameters.

## Test and Build Signals

There are no in-file tests. Build signals include successful compilation with `cs46xx.h`, PCI table export through `MODULE_DEVICE_TABLE`, and registration via `module_pci_driver`. Runtime signals include successful `snd_card_register`, longname containing BA0/BA1 addresses and IRQ, and clean failure unwinding through `snd_card_free` when setup steps fail.
