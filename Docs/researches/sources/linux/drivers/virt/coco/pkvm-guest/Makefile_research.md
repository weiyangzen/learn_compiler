# Research: sources/linux/drivers/virt/coco/pkvm-guest/Makefile

## Purpose
Builds the Arm pKVM protected guest support object.

## Important APIs/Data Structures
Contains `obj-$(CONFIG_ARM_PKVM_GUEST) += arm-pkvm-guest.o`.

## Control Flow
Kbuild emits the object when the bool is selected.

## Dependencies
Depends on top-level CoCo Makefile recursion and `CONFIG_ARM_PKVM_GUEST`.

## Integration Points
Connects `arm-pkvm-guest.c` to the kernel image.

## Risks
Single-object build file; source splits require explicit updates.

## Test/Build Signals
Build with `CONFIG_ARM_PKVM_GUEST=y` should include `arm-pkvm-guest.o`.
