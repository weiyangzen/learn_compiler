# Research: sources/linux/drivers/vdpa/octeon_ep/Makefile

## Purpose
This Makefile builds the Octeon EP vDPA module from its main and hardware helper objects when `CONFIG_OCTEONEP_VDPA` is enabled.

## Important APIs/data structures
`obj-$(CONFIG_OCTEONEP_VDPA) += octep_vdpa.o` declares the final module/object. The component assignments link `octep_vdpa_main.o` and `octep_vdpa_hw.o` into `octep_vdpa.o`.

## Control flow
Kbuild compiles the Octeon EP vDPA sources only when the Kconfig symbol is enabled. Because the Kconfig entry depends on `m`, this path is intended for module builds.

## Dependencies
The Makefile depends on `OCTEONEP_VDPA`, which requires PCI MSI and module builds. The referenced source objects are outside this work item, while `octep_vdpa.h` in this work item provides their shared declarations.

## Integration points
The top-level vDPA Makefile enters `octeon_ep/` under `CONFIG_OCTEONEP_VDPA`. This Makefile links the main vDPA-facing implementation with the hardware access implementation.

## Risks
The component names must stay synchronized with source files; otherwise the final module will fail to build. Since this file references objects not included in this work item, report conclusions about runtime behavior are limited to build wiring.

## Test/build signals
Enabling `CONFIG_OCTEONEP_VDPA=m` should compile `octep_vdpa_main.o` and `octep_vdpa_hw.o` and link them into `octep_vdpa.ko`.
