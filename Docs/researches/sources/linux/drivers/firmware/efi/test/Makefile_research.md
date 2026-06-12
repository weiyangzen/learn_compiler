# Research: sources/linux/drivers/firmware/efi/test/Makefile

## Purpose
Builds the EFI runtime-services test driver object when `CONFIG_EFI_TEST` is selected.

## Important APIs/data structures
The single kbuild rule is `obj-$(CONFIG_EFI_TEST) += efi_test.o`.

## Control flow
Kbuild includes `efi_test.o` in the directory build only when the config symbol evaluates to built-in or module.

## Dependencies
Depends on the surrounding kernel kbuild system and the `CONFIG_EFI_TEST` Kconfig symbol defined elsewhere.

## Integration points
Connects `efi_test.c` to the EFI firmware driver build under the EFI test subdirectory.

## Risks
No local dependency expression appears here; missing or misconfigured Kconfig dependencies would surface as compile failures in `efi_test.c`.

## Test/build signals
Expected build products are built-in code for `y` or an `efi_test.ko` module for `m`.
