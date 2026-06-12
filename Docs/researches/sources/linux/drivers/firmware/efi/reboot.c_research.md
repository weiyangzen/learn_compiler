# Research: sources/linux/drivers/firmware/efi/reboot.c

## Purpose

This file routes Linux reboot and optional poweroff operations through EFI Runtime Services `ResetSystem()`, accounting for reset-mode quirks and capsule-update requirements.

## Important APIs/Data Structures

- Global `efi_reboot_quirk_mode` can force a firmware reset mode.
- `efi_reboot()` maps Linux reboot modes to EFI warm/cold reset, checks pending capsule reset requirements, and calls `efi.reset_system()`.
- Weak `efi_poweroff_required()` lets platforms request EFI shutdown poweroff.
- `efi_power_off()` calls `EFI_RESET_SHUTDOWN`.
- `efi_shutdown_init()` registers a sys-off handler when runtime reset is supported and poweroff is required.

## Control Flow

Reboot first verifies `ResetSystem` support, chooses warm for warm/soft Linux reboot and cold otherwise, applies quirk override, asks capsule code whether a pending update requires a specific reset type, warns if it overrides the requested type, and invokes firmware reset. Late init registers a higher-priority firmware poweroff handler only for platforms that opt in.

## Dependencies

It depends on EFI runtime service wrappers, reboot/sys-off infrastructure, capsule update state, and platform-specific weak override definitions.

## Integration Points

The kernel reboot path can call `efi_reboot()` as an architecture or platform restart method. Capsule updates depend on this file to perform the reset type firmware requires for update processing. Poweroff integration competes with ACPI poweroff priority by registering just above firmware priority.

## Risks

`ResetSystem()` may not return; if it fails silently, reboot can hang. A wrong capsule reset mode can break firmware update application. Quirk modes must be platform-specific because forcing shutdown/warm/cold can regress other systems.

## Test/Build Signals

Runtime signals include successful EFI reboot/poweroff, capsule-update warning messages when reset mode changes, and sys-off handler registration only when required. Build signal is EFI runtime reset support compiling with reboot infrastructure.
