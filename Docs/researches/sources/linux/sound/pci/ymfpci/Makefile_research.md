# Research: sources/linux/sound/pci/ymfpci/Makefile

## Purpose

This Makefile defines the ALSA Yamaha DS-1/DS-1E PCI driver object composition. It links the PCI probe/front-end source with the core hardware, PCM, mixer, firmware, timer, and PM implementation.

## Important APIs and Data Structures

- `snd-ymfpci-y := ymfpci.o ymfpci_main.o` composes the `snd-ymfpci` driver object.
- `obj-$(CONFIG_SND_YMFPCI) += snd-ymfpci.o` adds the driver to Kbuild when Yamaha YMFPCI support is enabled.

## Control Flow

Kbuild compiles `ymfpci.c` and `ymfpci_main.c`, then links them into `snd-ymfpci.o` whenever `CONFIG_SND_YMFPCI` is built-in or modular.

## Dependencies

The file depends on the parent ALSA PCI Kbuild context and the Kconfig symbol `CONFIG_SND_YMFPCI`. The named C sources depend on ALSA PCM/AC'97/timer/rawmidi support, firmware loading, and PCI infrastructure.

## Integration Points

This Makefile is the build glue between the PCI registration in `ymfpci.c` and the exported implementation functions in `ymfpci_main.c`, including `snd_ymfpci_create()`, PCM constructors, mixer setup, timer setup, and PM ops.

## Risks

Removing either object from `snd-ymfpci-y` causes missing PCI registration or unresolved implementation symbols. A Kconfig symbol mismatch would omit the driver despite source availability.

## Test and Build Signals

The expected build signal is that enabling `CONFIG_SND_YMFPCI` builds `snd-ymfpci.o` with both objects and no unresolved references to the functions declared in `ymfpci.h`.
