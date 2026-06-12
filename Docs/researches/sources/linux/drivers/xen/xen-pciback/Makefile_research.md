# Research: sources/linux/drivers/xen/xen-pciback/Makefile

## Purpose
This Makefile defines how the Xen PCI backend object is built for either full PCI device backend support or the stub variant.

## Important APIs and Data Structures
The build target is `xen-pciback.o`. It is selected by either `CONFIG_XEN_PCIDEV_BACKEND` or `CONFIG_XEN_PCIDEV_STUB`. The composite object includes core files `pci_stub.o`, `pciback_ops.o`, `xenbus.o`, config-space handling files, `vpci.o`, and `passthrough.o`.

## Control Flow
There is no runtime control flow. Kbuild appends objects into `xen-pciback-y`, and the comment documents why two `obj-*` lines are needed because `CONFIG_XEN_PCI_STUB` behavior prevents expressing the build with a single combined line.

## Dependencies
It depends on Kbuild configuration symbols for Xen PCI backend/stub support and on all listed source objects compiling within the `drivers/xen/xen-pciback` directory.

## Integration Points
The Makefile ties together the config-space overlay, Xenbus protocol, PCI stub ownership, vPCI, and passthrough backend into one module/built-in object used by Xen PCI passthrough.

## Risks
The backend and stub config options are documented as mutually exclusive; violating that assumption could attempt duplicate object inclusion. Missing any listed object breaks link-time symbols used across pciback modules.

## Test and Build Signals
Build signals include successful compilation with `CONFIG_XEN_PCIDEV_BACKEND=y/m` and with `CONFIG_XEN_PCIDEV_STUB`. Link success verifies that config-space and passthrough symbols are included in `xen-pciback.o`.
