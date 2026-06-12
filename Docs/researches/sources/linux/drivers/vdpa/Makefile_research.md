# Research: sources/linux/drivers/vdpa/Makefile

## Purpose
This Makefile is the top-level build dispatcher for vDPA support. It maps Kconfig symbols to the core `vdpa.o` object and to vendor or feature subdirectories.

## Important APIs/data structures
The file uses kernel build `obj-$(CONFIG_...)` variables. `CONFIG_VDPA` builds `vdpa.o`; simulator, userspace, IFCVF, MLX5, virtio-pci bridge, Alibaba ENI, SolidRun, PDS, and Octeon EP symbols include their matching subdirectories.

## Control flow
Kbuild evaluates each `obj-$(CONFIG_SYMBOL)` assignment based on whether the symbol is built-in, module, or disabled. Enabled subdirectories then evaluate their own Makefiles to build final objects or modules.

## Dependencies
The dependencies are the Kconfig symbols defined in `drivers/vdpa/Kconfig` and in vendor subsystem Kconfig files. It relies on standard Linux kbuild recursion into subdirectories.

## Integration points
This file connects `Kconfig` choices to concrete compilation. The entries for `ifcvf/`, `mlx5/`, `alibaba/`, and `octeon_ep/` correspond to source files in this work item.

## Risks
The Makefile is small, but symbol mismatches would silently omit a driver or build a directory under the wrong configuration. Ordering is not complex here, but missing the core `vdpa.o` for `CONFIG_VDPA` would break all bus-level support.

## Test/build signals
Build signals are visible in `make drivers/vdpa/` output and final module lists. Enabling a symbol should produce either the core object or the expected subdirectory module without unresolved references.
