# Research: sources/linux/drivers/media/pci/mantis/Makefile

## Purpose
Specifies how the Mantis core, Mantis card, and Hopper card driver objects are built from local source files.

## Important APIs/Data Structures
Object groups are `mantis_core-objs`, `mantis-objs`, and `hopper-objs`. Build targets are controlled by `CONFIG_MANTIS_CORE`, `CONFIG_DVB_MANTIS`, and `CONFIG_DVB_HOPPER`. `ccflags-y` adds the DVB frontend include path.

## Control Flow
Kbuild combines listed objects into composite modules based on enabled configuration symbols. Core functionality is separate from Mantis and Hopper card tables/configuration objects.

## Dependencies
Depends on the Kconfig symbols from `Kconfig` and headers under `drivers/media/dvb-frontends/` for frontend attachment code.

## Integration Points
`mantis_ca.c` is part of `mantis_core.o`; `hopper_cards.c` and `hopper_vp3028.c` are part of `hopper.o`. This file is the build integration point for the listed Mantis/Hopper source files.

## Risks
Incorrect object grouping can omit required core features or link card-specific code into the wrong module. Include path changes can break frontend header discovery.

## Test/Build Signals
Build `CONFIG_MANTIS_CORE=m`, `CONFIG_DVB_MANTIS=m`, and `CONFIG_DVB_HOPPER=m` to verify composite object linkage and frontend include resolution.
