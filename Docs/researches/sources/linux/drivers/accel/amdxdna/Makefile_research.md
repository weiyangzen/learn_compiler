# Research: sources/linux/drivers/accel/amdxdna/Makefile

## Purpose
This file defines the object list that is linked into the `amdxdna` driver module/object.

## Important APIs/data structures
- `amdxdna-y := ...`: aggregate object list for the composite driver.
- `obj-$(CONFIG_DRM_ACCEL_AMDXDNA) = amdxdna.o`: final target binding.
- Included objects in this subset: `aie2_ctx.o`, `aie2_error.o`, `aie2_message.o`, plus many neighboring PCI/PM/IOMMU/mailbox helpers not included in this work item.

## Control flow
If `CONFIG_DRM_ACCEL_AMDXDNA` is enabled, kbuild compiles each object listed in `amdxdna-y` and links them into `amdxdna.o`, which becomes the built-in object or module body. The listed objects reveal subsystem partitioning: context management, firmware messaging, async error handling, PCI plumbing, power management, mailbox support, and register descriptions.

## Dependencies
- kbuild and the `CONFIG_DRM_ACCEL_AMDXDNA` symbol.
- Source/object availability for every file in `amdxdna-y`.

## Integration points
- Shows that `aie2_ctx.c`, `aie2_error.c`, and `aie2_message.c` are not standalone modules; they are internal components of a larger linked driver.
- Reveals neighboring components that these files likely depend on by symbol, such as `amdxdna_mailbox.o`, `amdxdna_iommu.o`, and `aie2_pci.o`.

## Risks
- Because the driver is linked from many translation units, symbol ownership and initialization ordering are easy integration hazards.
- Omitting an object from `amdxdna-y` can create unresolved symbols or silently remove functionality.

## Test/build signals
- Successful linkage of `amdxdna.o` is a strong integration test because it exercises cross-file symbol dependencies.
- The object list itself is the best build signal for this subset: these files are expected to compile as internal pieces, not as independent modules.
