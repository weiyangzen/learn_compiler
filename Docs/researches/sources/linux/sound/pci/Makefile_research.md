# Research: sources/linux/sound/pci/Makefile

## Purpose

`sound/pci/Makefile` maps ALSA PCI Kconfig symbols to kbuild targets and subdirectories. It defines composite module objects for a subset of PCI sound drivers and descends into PCI sound subdirectories when ALSA sound support is enabled.

## Important APIs and Data Structures

- Composite object lists such as `snd-ad1889-y := ad1889.o`, `snd-ens1370-y := ens1370.o ak4531_codec.o`, and `snd-intel8x0-y := intel8x0.o`.
- Conditional top-level object rules such as `obj-$(CONFIG_SND_AD1889) += snd-ad1889.o` and `obj-$(CONFIG_SND_VIA82XX_MODEM) += snd-via82xx-modem.o`.
- `obj-$(CONFIG_SND) += ...` descends into subdirectories including `ac97/`, `ali5451/`, `au88x0/`, `ca0106/`, `cs46xx/`, `cs5535audio/`, `echoaudio/`, `emu10k1/`, `ice1712/`, `oxygen/`, `riptide/`, `trident/`, `ymfpci/`, and others.

## Control Flow

kbuild evaluates the composite object variables, then includes each `obj-$(CONFIG_...)` target when the matching symbol is built-in or modular. If `CONFIG_SND` is enabled, kbuild enters the listed subdirectories so their own Makefiles can decide which modules to build.

## Dependencies

The file depends on Kconfig symbols from `sound/pci/Kconfig` and the ALSA top-level `CONFIG_SND`. It assumes source files named by each composite target exist in `sound/pci/` and that subdirectories provide their own Makefiles.

## Integration Points

This is the build bridge from PCI Kconfig options to concrete driver objects. It also integrates the AC97 codec subdirectory, whose `Makefile` builds `snd-ac97-codec.o` for drivers that select `SND_AC97_CODEC`.

## Risks

The file and Kconfig must stay synchronized. Some Kconfig symbols are built in subdirectories rather than as top-level object rules; missing subdirectory descent would silently prevent those drivers from building. Multi-object modules such as `snd-ens1370` depend on all listed objects being available and compatible with one module namespace.

## Test/Build Signals

Build signals include expected `snd-*.o` or `snd-*.ko` outputs for each enabled direct target, descent into `ac97/` and other subdirectories when `CONFIG_SND` is enabled, and no orphan Kconfig option that lacks a reachable Makefile target.
