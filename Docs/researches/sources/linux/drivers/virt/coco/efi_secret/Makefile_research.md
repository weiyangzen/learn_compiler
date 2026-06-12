# Research: sources/linux/drivers/virt/coco/efi_secret/Makefile

## Purpose
Builds the EFI secret area driver object when `CONFIG_EFI_SECRET` is enabled.

## Important APIs/Data Structures
Contains `obj-$(CONFIG_EFI_SECRET) += efi_secret.o`.

## Control Flow
Kbuild emits `efi_secret.o` as built-in or module according to the tristate.

## Dependencies
Depends on the local Kconfig symbol and top-level CoCo Makefile recursion.

## Integration Points
Connects `efi_secret.c` to the confidential-computing build.

## Risks
No composite object is present; future source splits require Makefile changes.

## Test/Build Signals
Targeted module build with `CONFIG_EFI_SECRET=m` should produce `efi_secret.ko`.
