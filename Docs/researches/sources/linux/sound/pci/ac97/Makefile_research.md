# Research: sources/linux/sound/pci/ac97/Makefile

## Purpose

`sound/pci/ac97/Makefile` builds the ALSA AC97 codec support module. It combines the core codec implementation, PCM helper implementation, and optional procfs support into `snd-ac97-codec.o`.

## Important APIs and Data Structures

- `snd-ac97-codec-y := ac97_codec.o ac97_pcm.o` defines the mandatory objects in the AC97 codec composite module.
- `snd-ac97-codec-$(CONFIG_SND_PROC_FS) += ac97_proc.o` adds procfs diagnostics when ALSA procfs support is configured.
- `obj-$(CONFIG_SND_AC97_CODEC) += snd-ac97-codec.o` connects the composite target to the Kconfig symbol selected by many PCI drivers.

## Control Flow

kbuild always includes `ac97_codec.o` and `ac97_pcm.o` in the composite target when `CONFIG_SND_AC97_CODEC` is enabled. If `CONFIG_SND_PROC_FS` is enabled, `ac97_proc.o` is added to the same target. The target is built-in or modular according to the AC97 codec symbol state.

## Dependencies

The Makefile depends on `CONFIG_SND_AC97_CODEC` and `CONFIG_SND_PROC_FS`. It assumes the AC97 source files are in the same directory and that top-level PCI Makefile descent reaches `sound/pci/ac97/`.

## Integration Points

The output `snd-ac97-codec` module provides exported functions such as `snd_ac97_bus()`, `snd_ac97_mixer()`, and codec power/resume/tuning helpers from `ac97_codec.c`, plus PCM helpers from `ac97_pcm.o`, to PCI controller drivers.

## Risks

Omitting `ac97_pcm.o` would break AC97 PCM setup users even if the mixer code compiled. Procfs functions in `ac97_local.h` become no-ops without `CONFIG_SND_PROC_FS`, so this Makefile must match those conditional declarations. Drivers selecting `SND_AC97_CODEC` rely on this target being reachable through `sound/pci/Makefile`.

## Test/Build Signals

Build signals include successful `snd-ac97-codec.o` linking with and without `CONFIG_SND_PROC_FS`, and module dependency resolution for AC97 controller drivers. Procfs-enabled builds should include `ac97_proc.o`; procfs-disabled builds should still compile through no-op helpers.
