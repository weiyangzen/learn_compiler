# Research: sources/linux/drivers/vdpa/pds/Makefile

## Purpose
This Makefile defines how the AMD/Pensando PDS vDPA driver is built from its local source files.

## Important APIs/Data Structures
It declares `obj-$(CONFIG_PDS_VDPA) := pds_vdpa.o`, making the composite module depend on the `CONFIG_PDS_VDPA` Kconfig symbol. The composite object list `pds_vdpa-y` contains `aux_drv.o`, `cmds.o`, `debugfs.o`, and `vdpa_dev.o`.

## Control Flow
There is no runtime control flow in this file. At kernel build time, Kbuild includes `pds_vdpa.o` only when `CONFIG_PDS_VDPA` is enabled. The four object files are linked into the final driver object in the listed order.

## Dependencies
The Makefile depends on Kbuild composite-object conventions. It assumes the local C files compile against the PDS core auxiliary-bus/adminq headers, vDPA core headers, virtio PCI modern helpers, and debugfs where enabled by the source.

## Integration Points
The resulting `pds_vdpa` module supplies the auxiliary driver, admin queue command wrappers, debugfs diagnostics, and vDPA device operations as one unit. It integrates with the broader vDPA subtree through the object selected by `CONFIG_PDS_VDPA`.

## Risks
Adding a new PDS source file without updating `pds_vdpa-y` would silently omit it from the module. Conversely, removing or renaming one of the listed files without updating this Makefile would break the build.

## Test/Build Signals
The primary signal is whether `make ... CONFIG_PDS_VDPA=m` or equivalent kernel builds produce `pds_vdpa.o`/`pds_vdpa.ko`. Link errors generally indicate missing symbols between the four component files or missing dependencies from the PDS core stack.
