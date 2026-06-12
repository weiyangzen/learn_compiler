# Research: sources/linux/drivers/virt/coco/sev-guest/Makefile

## Purpose
Builds the AMD SEV guest driver object.

## Important APIs/Data Structures
Contains `obj-$(CONFIG_SEV_GUEST) += sev-guest.o`.

## Control Flow
Kbuild emits the object as built-in or module according to `CONFIG_SEV_GUEST`.

## Dependencies
Depends on the local Kconfig symbol and CoCo Makefile recursion.

## Integration Points
Connects `sev-guest.c` to the kernel build and to the shared TSM report object selected by Kconfig.

## Risks
Single-object module; source splits need Makefile changes.

## Test/Build Signals
Build with `CONFIG_SEV_GUEST=m` should produce `sev-guest.ko`.
