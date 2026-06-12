# Research: sources/linux/drivers/firmware/efi/libstub/secureboot.c

## Purpose

This file determines the EFI Secure Boot mode visible to the stub, including shim's temporary insecure-mode override. It provides the security policy input used by DTB loading and x86 boot parameters.

## Important APIs/Data Structures

- `get_var()` wraps `get_efi_var()` for use by generic `efi_get_secureboot_mode()`.
- `efi_get_secureboot()` returns `enum efi_secureboot_mode`.
- It reads shim variable `MokSBStateRT` under `EFI_SHIM_LOCK_GUID` to honor nonvolatile-attribute-free insecure mode.
- It logs when Secure Boot is enabled or cannot be determined.

## Control Flow

The function asks common EFI code for SecureBoot/SetupMode state. If Secure Boot is not enabled, it returns that mode. If enabled, it probes shim's MOK secure-boot state; a volatile value of 1 disables the reported mode, while missing or unsuitable values leave Secure Boot enabled.

## Dependencies

It depends on EFI variable access, shim GUID definitions, and `efi_get_secureboot_mode()` from common EFI support.

## Integration Points

FDT code uses this result to reject unauthenticated command-line DTBs unless Secure Boot is definitely disabled. x86 code stores it in `boot_params->secure_boot` when the bootloader did not already do so.

## Risks

Failing closed is intentional: unknown state is treated as unsafe for unauthenticated DTB loading. Incorrect handling of shim's nonvolatile attribute could let a persistent variable weaken Secure Boot policy. Variable reads may fail for firmware reasons unrelated to security state.

## Test/Build Signals

Runtime signals include early log messages for enabled/unknown Secure Boot and policy behavior for `dtb=`. Tests should cover Secure Boot enabled, disabled, setup mode, shim insecure mode, and variable read failures.
