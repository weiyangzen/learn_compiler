# Research: sources/linux/drivers/tee/qcomtee/Makefile

## Purpose
`qcomtee/Makefile` defines the source composition of the Qualcomm TEE driver object.

## Important APIs/Data Structures
The key build rules are `obj-$(CONFIG_QCOMTEE) += qcomtee.o` and the `qcomtee-objs` list: `async.o`, `call.o`, `core.o`, `mem_obj.o`, `primordial_obj.o`, `shm.o`, and `user_obj.o`.

## Control Flow
Kbuild compiles and links the listed objects into `qcomtee.o` when `CONFIG_QCOMTEE` is enabled. Disabled configurations skip the whole directory object.

## Dependencies
It depends on kbuild object aggregation and all listed implementation files being present and mutually linkable.

## Integration Points
This file connects the QCOMTEE Kconfig symbol to the implementation units, including `async.c` from this work item.

## Risks
Removing or renaming an object can drop driver functionality or create unresolved references. Because object order is explicit, initcall/link-time symbol dependencies should be kept compatible with the existing layout.

## Test/Build Signals
Signals include successful `qcomtee.o` linkage under `CONFIG_QCOMTEE`, no unresolved symbols among object, memory, shared-memory, and async helpers, and modpost coverage for the resulting driver.
