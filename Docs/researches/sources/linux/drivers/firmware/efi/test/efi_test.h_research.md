# Research: sources/linux/drivers/firmware/efi/test/efi_test.h

## Purpose
Defines the userspace ioctl ABI consumed by the EFI test misc driver.

## Important APIs/data structures
Packed request structs include `efi_getvariable`, `efi_setvariable`, `efi_getnextvariablename`, `efi_queryvariableinfo`, `efi_gettime`, `efi_settime`, wake-time structs, monotonic count, capsule capabilities, and reset-system. `EFI_RUNTIME_*` macros assign `_IO*` command numbers.

## Control flow
No executable flow. Userspace fills one request struct, invokes the matching ioctl, and receives an EFI status through the provided status pointer.

## Dependencies
Depends on `linux/efi.h` for EFI primitive types, GUIDs, capsule headers, status, and time types.

## Integration points
Included by `efi_test.c` and by compatible userspace test programs that know this ABI.

## Risks
The ABI carries raw userspace pointers inside packed structs, so 32-bit compatibility, alignment, and pointer validation matter in the driver implementation.

## Test/build signals
Compile coverage follows `CONFIG_EFI_TEST`. ABI tests should verify ioctl numbers remain stable and request structures match the userspace harness.
