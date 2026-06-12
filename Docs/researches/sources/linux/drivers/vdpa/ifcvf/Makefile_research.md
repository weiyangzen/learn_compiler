# Research: sources/linux/drivers/vdpa/ifcvf/Makefile

## Purpose
This Makefile builds the Intel IFC VF vDPA driver as a composed object from its main vDPA integration file and low-level hardware access file.

## Important APIs/data structures
`obj-$(CONFIG_IFCVF) += ifcvf.o` declares the final driver object. `ifcvf-$(CONFIG_IFCVF) += ifcvf_main.o ifcvf_base.o` links the PCI/vDPA management layer and base virtio PCI helper layer into that object.

## Control flow
Kbuild compiles nothing when `CONFIG_IFCVF` is disabled. When enabled, `ifcvf_main.c` and `ifcvf_base.c` are compiled and linked together into `ifcvf.o`.

## Dependencies
The build depends on the `IFCVF` Kconfig symbol, which requires PCI MSI. The source files depend on modern virtio PCI headers and vDPA core APIs.

## Integration points
The top-level vDPA Makefile recurses into this directory. This Makefile ties `ifcvf_main.c` calls to helper functions implemented in `ifcvf_base.c` and declared in `ifcvf_base.h`.

## Risks
If either object is omitted, the driver will fail to link because the main file relies on base helper definitions. The object name must match module naming expectations in Kconfig help text.

## Test/build signals
Enabling `CONFIG_IFCVF=m` should produce an `ifcvf` module containing both source files. `modinfo` should show the module metadata emitted by `ifcvf_main.c`.
