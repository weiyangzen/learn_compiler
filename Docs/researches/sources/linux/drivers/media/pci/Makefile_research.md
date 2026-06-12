# Research: sources/linux/drivers/media/pci/Makefile

## Purpose
This Makefile controls build descent for PCI/PCIe media driver subdirectories. It includes always-visited digital/common subdirectories and conditionally descends into capture or hybrid driver directories based on Kconfig symbols.

## Important APIs/Data Structures
- The unconditional `obj-y` list includes digital-TV related directories such as `ttpci/`, `b2c2/`, `pluto2/`, `dm1105/`, `pt1/`, `pt3/`, `mantis/`, `ngene/`, `ddbridge/`, `saa7146/`, `smipcie/`, `netup_unidvb/`, and `intel/`.
- Conditional entries map `CONFIG_VIDEO_*` symbols to video capture/hybrid subdirectories including bt8xx, cobalt, cx18, cx23885, cx25821, cx88, dt3155, ivtv, mgb4, saa7134, saa7164, solo6x10, tw5864, tw686x, tw68, and zoran.

## Control Flow
There is no runtime control flow. The file determines which subdirectories kbuild visits and which are guarded by driver-specific symbols.

## Dependencies
- Driver-specific Kconfig symbols decide conditional video subdirectory builds.
- Unconditional subdirectories rely on their own nested Makefiles to guard object selection.

## Integration Points
- Must remain aligned with `drivers/media/pci/Kconfig` sourced submenus.
- The B2C2 PCI Makefile is reached unconditionally, but its object is selected only by `CONFIG_DVB_B2C2_FLEXCOP_PCI`.

## Risks
- The comments request sorted ordering; misplaced entries make maintenance harder and can hide accidental duplication.
- Unconditional descent makes nested Makefile guards important for disabled drivers.
- Kconfig/Makefile drift can create visible options that do not build or build paths without visible options.

## Test/Build Signals
- Build with media PCI support and representative `CONFIG_VIDEO_*`/DVB PCI symbols enabled.
- Build with all listed symbols disabled should still complete because unconditional subdirectories must not emit unwanted objects.
