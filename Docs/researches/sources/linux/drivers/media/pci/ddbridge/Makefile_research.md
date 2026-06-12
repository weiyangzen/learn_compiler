# Research: sources/linux/drivers/media/pci/ddbridge/Makefile

## Purpose
`ddbridge/Makefile` defines how the Digital Devices bridge driver is built from its component objects and which include paths are needed for DVB frontend and tuner headers.

## Important APIs/Data Structures
- `ddbridge-objs` aggregates `ddbridge-main.o`, `ddbridge-core.o`, `ddbridge-ci.o`, `ddbridge-hw.o`, `ddbridge-i2c.o`, `ddbridge-max.o`, `ddbridge-mci.o`, and `ddbridge-sx8.o` into the `ddbridge.o` module/built-in object.
- `obj-$(CONFIG_DVB_DDBRIDGE)` builds `ddbridge.o` and `ddbridge-dummy-fe.o`.
- `ccflags-y` adds media frontend and tuner include directories.

## Control Flow
The kernel build system includes these objects only when `CONFIG_DVB_DDBRIDGE` is enabled. The `ddbridge-objs` list controls link order inside the composite driver object, while `ccflags-y` affects compilation of all objects in this directory.

## Dependencies
This file depends on the Kbuild infrastructure, the `CONFIG_DVB_DDBRIDGE` symbol from Kconfig, source files in the ddbridge directory, and headers under `drivers/media/dvb-frontends/` and `drivers/media/tuners/`.

## Integration Points
`ddbridge-ci.c` is explicitly part of the composite `ddbridge.o` object through this Makefile. Kconfig controls whether the Makefile entries become active. Include flags support direct includes like `cxd2099.h` in `ddbridge-ci.c`.

## Risks
Removing or reordering objects can break symbol resolution or initialization assumptions across ddbridge components. Include path changes can hide dependencies on non-local headers. Building `ddbridge-dummy-fe.o` alongside `ddbridge.o` means dummy frontend code is always present when the driver is enabled.

## Test/Build Signals
Build validation is the main signal: `make M=drivers/media/pci/ddbridge` or a full kernel media build should compile all listed objects with `CONFIG_DVB_DDBRIDGE`. Link errors identify missing object membership, and include errors identify stale `ccflags-y` assumptions.
