# Research: sources/linux/drivers/uio/uio_dfl.c

## Purpose
This file is a generic UIO driver for selected Intel Device Feature List (DFL) features. It exposes a DFL feature MMIO resource to userspace without IRQ support.

## Important APIs and Data Structures
The main function is `uio_dfl_probe()`. It allocates `struct uio_info`, fills `mem[0]` from `ddev->mmio_res`, and registers through `devm_uio_register_device()`. The DFL ID table covers selected FME and PORT feature IDs such as Ethernet group, HSSI subsystem, vendor-specific, and IOPLL user clock.

## Control Flow
When a matching DFL device probes, the driver creates a UIO device named `uio_dfl`, aligns the feature resource to page boundaries, stores the page offset in `uiomem->offs`, sets `UIO_MEM_PHYS`, disables IRQs with `UIO_IRQ_NONE`, and lets devres unregister automatically on detach.

## Dependencies
The file depends on the DFL bus, UIO core, resource helpers, and device-managed allocation/registration.

## Integration Points
It registers a `dfl_driver` named `uio_dfl` and relies on the DFL framework to enumerate features and supply `mmio_res`. UIO core exposes the mapped feature through `/dev/uioX` and `maps/map0`.

## Risks
No interrupt support exists, so userspace must poll or use another notification path. The driver intentionally exposes vendor or subsystem feature MMIO directly to userspace, requiring deployment controls. Page alignment must be correct so userspace can mmap resources starting at non-page-aligned physical addresses.

## Test and Build Signals
Build requires `CONFIG_UIO_DFL`, DFL, and UIO core. Runtime signals include matching DFL feature IDs, a UIO device named `uio_dfl`, map0 with correct name/address/offset/size, and successful userspace mmap of the feature resource.
