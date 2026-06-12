# Research: sources/linux/drivers/virt/coco/arm-cca-guest/Makefile

## Purpose
Builds the Arm CCA guest driver object when enabled.

## Important APIs/Data Structures
Contains `obj-$(CONFIG_ARM_CCA_GUEST) += arm-cca-guest.o`.

## Control Flow
Kbuild emits the object as built-in or module according to the tristate value.

## Dependencies
Depends on `CONFIG_ARM_CCA_GUEST` from the local Kconfig and top-level recursion from the CoCo Makefile.

## Integration Points
Connects `arm-cca-guest.c` to the kernel build.

## Risks
No composite object list exists; adding more source files later would require updating this Makefile.

## Test/Build Signals
Targeted build with `CONFIG_ARM_CCA_GUEST=m` should produce `arm-cca-guest.ko`.
