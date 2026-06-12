# Research: sources/linux/drivers/firmware/efi/test/efi_test.c

## Purpose
Exposes EFI runtime service calls to privileged userspace through a misc device named `efi_test`, primarily for firmware/runtime-service testing.

## Important APIs/data structures
Implements ioctl handlers for variable, time, wake time, monotonic count, capsule capability, reset, and runtime-supported-mask requests described in `efi_test.h`. Helpers copy UCS-2 strings and user buffers safely.

## Control flow
Module init registers the misc device. `open` enforces lockdown policy and `CAP_SYS_ADMIN`. `efi_test_ioctl()` dispatches commands to per-service wrappers that copy arguments from userspace, call the matching `efi.*` runtime function, write EFI status back, and return Linux errors for failed operations.

## Dependencies
Uses miscdevice, uaccess, security lockdown, capabilities, EFI runtime dispatch table, slab allocation, and the local ioctl ABI header.

## Integration points
Provides `/dev/efi_test` for userspace EFI test suites. It directly exercises the active EFI runtime backend, including native firmware, generic efivars, or alternate providers.

## Risks
This is a privileged firmware-call bridge; reset-system and variable writes can be destructive. Buffer-size handling and user pointer copying are critical, especially for capsule arrays and variable-name enumeration.

## Test/build signals
Built by `CONFIG_EFI_TEST`. Runtime tests require opening `/dev/efi_test` as an admin-capable process outside EFI lockdown restrictions and verifying ioctl status propagation.
