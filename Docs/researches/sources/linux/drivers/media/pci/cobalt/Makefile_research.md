# Research: sources/linux/drivers/media/pci/cobalt/Makefile

## Purpose
Defines the object composition for the Cobalt driver module and ties it to `CONFIG_VIDEO_COBALT`.

## Important APIs/Data Structures
The `cobalt-objs` variable lists the linked implementation units: driver probe/remove, IRQ, V4L2, I2C, Omnitek DMA, flash, CPLD, and ALSA main/PCM files. `obj-$(CONFIG_VIDEO_COBALT) += cobalt.o` controls inclusion.

## Control Flow
No runtime flow exists here. At build time, Kbuild compiles the listed objects into a single `cobalt.o` module or built-in object.

## Dependencies
Depends on the Kconfig option and on all referenced source files being present and link-compatible. The object list reflects dependencies on media, I2C, MTD, DMA, PCI, and ALSA code from the Cobalt directory.

## Integration Points
Integrates this directory into the kernel media build. Link order places `cobalt-driver.o` first, but exported symbols are resolved across all listed objects.

## Risks
Any new source file providing required symbols must be added here. Because ALSA objects are unconditionally included in `cobalt-objs`, Kconfig must continue to guarantee `SND` and `SND_PCM` availability.

## Test/Build Signals
The direct signal is that `make M=drivers/media/pci/cobalt` or a full kernel build creates `cobalt.o` without unresolved symbols. Removing any listed object should cause missing symbol failures for the corresponding subsystem.
