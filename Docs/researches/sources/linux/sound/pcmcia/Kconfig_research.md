# Research: sources/linux/sound/pcmcia/Kconfig

## Purpose

`sound/pcmcia/Kconfig` declares the ALSA PCMCIA sound-device configuration menu and the selectable PCMCIA drivers in this subset: Digigram VXpocket and Sound Core PDAudioCF.

## Important APIs and Data Structures

- `menuconfig SND_PCMCIA` enables the PCMCIA sound device menu.
- The menu depends on `PCMCIA` and `HAS_IOPORT` and defaults to `y`.
- `config SND_VXPOCKET` is a tristate option that selects `SND_VX_LIB`.
- `config SND_PDAUDIOCF` is a tristate option that selects `SND_PCM`.

## Control Flow

Kconfig first exposes `SND_PCMCIA` only when PCMCIA and I/O port support are available. Inside `if SND_PCMCIA && PCMCIA`, users may select the VXpocket or PDAudioCF drivers as built-ins or modules. Selected symbols drive the PCMCIA subdirectory Makefiles.

## Dependencies

This file depends on global Kconfig symbols `PCMCIA`, `HAS_IOPORT`, `SND_VX_LIB`, and `SND_PCM`. The driver choices depend on PCMCIA card services and I/O port access because these cards are register-based PCMCIA devices.

## Integration Points

The symbols declared here control compilation in `sound/pcmcia/Makefile` and `sound/pcmcia/pdaudiocf/Makefile`. The help text also documents the module names users should expect, such as `snd-pdaudiocf`.

## Risks

If dependencies are too loose, drivers can be offered on platforms without PCMCIA or I/O port support. If dependencies are too strict, valid PCMCIA sound hardware becomes unbuildable. Missing `select SND_PCM` for PDAudioCF would break its PCM implementation build.

## Test and Build Signals

Configuration signals include `SND_PCMCIA` appearing only with `PCMCIA` and `HAS_IOPORT`, `SND_PDAUDIOCF=m/y` selecting PCM support, and the resulting build including the correct PCMCIA driver module objects.
