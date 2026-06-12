# Research: sources/linux/drivers/vdpa/virtio_pci/Makefile

## Purpose
This Makefile wires the virtio-pci vDPA bridge into the kernel build.

## Important APIs and Data Structures
The only build target is `vp_vdpa.o`, selected by `CONFIG_VP_VDPA`. There are no runtime APIs or C data structures in this file.

## Control Flow
Kbuild includes `vp_vdpa.o` in the directory object list when `CONFIG_VP_VDPA` is enabled. If the option is disabled, no object from this directory is built.

## Dependencies
The dependency is entirely through Kconfig: `CONFIG_VP_VDPA` must be defined by the vDPA/virtio-pci configuration. The object itself depends on PCI, virtio PCI modern, and vDPA core headers in `vp_vdpa.c`.

## Integration Points
This is the build integration point for `sources/linux/drivers/vdpa/virtio_pci/vp_vdpa.c`, causing it to participate in module or built-in linking according to the tristate value.

## Risks
The main risk is configuration drift: if `vp_vdpa.c` gains split objects, this Makefile must be updated. A missing `CONFIG_VP_VDPA` selection results in the driver silently not being compiled.

## Test and Build Signals
The direct signal is that enabling `CONFIG_VP_VDPA` produces `vp_vdpa.o` or the corresponding module and disabling it omits the object.
