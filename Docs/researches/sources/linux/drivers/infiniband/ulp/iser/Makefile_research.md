# Research: sources/linux/drivers/infiniband/ulp/iser/Makefile

## Purpose
This Makefile describes how to build the iSER initiator driver object. It connects `CONFIG_INFINIBAND_ISER` to the composite `ib_iser.o` target and lists the C objects that make up that target.

## Important APIs and Data Structures
The build variable `obj-$(CONFIG_INFINIBAND_ISER)` adds `ib_iser.o` when the Kconfig symbol is enabled. `ib_iser-y` is the composite object list: `iser_verbs.o`, `iser_initiator.o`, `iser_memory.o`, and `iscsi_iser.o`.

## Control Flow
There is no runtime flow. During kbuild evaluation, `CONFIG_INFINIBAND_ISER=m` builds `ib_iser.ko`; `CONFIG_INFINIBAND_ISER=y` links `ib_iser.o` into the built-in image; `n` omits the objects. kbuild combines the listed `ib_iser-y` members into the composite target.

## Dependencies
The Makefile depends on the Kconfig symbol defined in `sources/linux/drivers/infiniband/ulp/iser/Kconfig`. The listed object files are not part of this work item, but their names indicate dependencies across verbs handling, initiator logic, memory registration, and iSCSI glue.

## Integration Points
This file is included by the parent InfiniBand ULP build. It is the build-time bridge between the iSER Kconfig option and the implementation objects in the same directory.

## Risks
Object-list drift is the main risk: adding/removing implementation files without updating `ib_iser-y` changes what is linked. Because the composite target is controlled entirely by `CONFIG_INFINIBAND_ISER`, dependency mistakes in Kconfig can surface as unresolved symbols here.

## Test and Build Signals
Build with `CONFIG_INFINIBAND_ISER=m` should produce `ib_iser.ko` from the four listed objects. Build with `CONFIG_INFINIBAND_ISER=y` should include the same composite object built-in. Build with the option disabled should skip the directory target.
