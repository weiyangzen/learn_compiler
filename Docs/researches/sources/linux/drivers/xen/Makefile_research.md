# Research: sources/linux/drivers/xen/Makefile

## Purpose
This Makefile maps Xen Kconfig symbols to built objects and composite modules. It defines the build topology for Xen core support, Dom0 helpers, userspace devices, backends/frontends, memory, event, grant, EFI, ACPI, and DMA integration.

## Important APIs/data structures
Key object lists include unconditional `grant-table.o`, `features.o`, `balloon.o`, `manage.o`, `time.o`, `mem-reservation.o`, `events/`, and `xenbus/`; Dom0 conditional lists for `arm-device.o`, `pci.o`, `dbgp.o`, `acpi.o`, `xen-acpi-pad.o`, and `pcpu.o`; and composite module definitions for `xen-evtchn`, `xen-gntdev`, `xen-gntalloc`, and `xen-privcmd`.

## Control flow
There is no runtime control flow. During build, `obj-y`, `obj-m`, and symbol-conditioned assignments choose which files compile and how module objects are linked.

## Dependencies
It depends on Kbuild variables and Kconfig symbols such as `CONFIG_XEN_DOM0`, `CONFIG_BLOCK`, `CONFIG_XEN_BALLOON`, `CONFIG_XEN_DEV_EVTCHN`, `CONFIG_XENFS`, `CONFIG_SWIOTLB_XEN`, `CONFIG_XEN_EFI`, `CONFIG_XEN_AUTO_XLATE`, and grant/virtio/backend options.

## Integration points
This file is the build integration point for all sources under `drivers/xen`, including `events/Makefile`. It also applies `-fno-stack-protector` to `features.o`.

## Risks
Missing object wiring causes configured drivers to vanish from builds. Incorrect composite module lists can omit required support files, especially for gntdev dma-buf or privcmd buffers. Dom0 helper objects must remain architecture- and subsystem-gated to avoid unsupported builds.

## Test/build signals
Use matrix builds with Xen guest, Xen Dom0, BLOCK disabled/enabled, USB/PCI/ACPI/EFI combinations, grant devices as modules, and virtio grant-DMA options. `make drivers/xen/` and full kernel builds should catch object-list regressions.
