# Research: sources/linux/drivers/thunderbolt/nhi.h

## Purpose

`nhi.h` defines the private interface between the NHI PCI driver, platform-specific NHI operation modules, and the rest of the Thunderbolt core. It declares firmware mailbox operations, firmware mode values, optional controller callbacks, and the PCI device IDs handled by the NHI driver.

## Important APIs and Data Structures

- `enum nhi_fw_mode` identifies firmware modes: safe mode, auth mode, endpoint mode, and connection-manager mode.
- `enum nhi_mailbox_cmd` defines supported inbound firmware mailbox commands such as saving devices, disconnecting PCIe paths, driver unload notification, disconnecting ports, and allowing all devices.
- `nhi_mailbox_cmd()` sends mailbox commands to NHI firmware.
- `nhi_mailbox_mode()` reads firmware operation mode from the outbound mailbox register.
- `struct tb_nhi_ops` is the extension point for controller-specific behavior: `init`, `suspend_noirq`, `resume_noirq`, runtime suspend/resume, and `shutdown`.
- `icl_nhi_ops` is declared as the Ice Lake style operation implementation.
- PCI device ID macros enumerate Intel Thunderbolt/USB4 NHI and bridge IDs from older Ridge families through newer platforms, plus the USB4 PCI class code.

## Control Flow

This header does not implement runtime control flow. It shapes dispatch in `nhi.c`: PCI ID table entries attach optional `tb_nhi_ops` through `driver_data`, probe stores that pointer in `nhi->ops`, and NHI PM/probe/shutdown paths call the hooks when present. Mailbox enums are consumed by `nhi_mailbox_cmd()` and by higher-level flows that need firmware coordination.

## Dependencies

- Includes `<linux/thunderbolt.h>` for Thunderbolt public kernel types.
- Depends on `struct tb_nhi`, whose full definition is provided elsewhere in the Thunderbolt core headers.
- Device IDs depend on Linux PCI vendor/class conventions and are consumed by the NHI PCI table.

## Integration Points

- Shared by `nhi.c` and `nhi_ops.c`.
- PCI ID constants are used by the NHI driver and by quirks/switch code that need to classify controller generations or hardware-specific behavior.
- `tb_nhi_ops` lets platform code keep register quirks and firmware handshakes out of the generic NHI ring and PCI lifecycle code.

## Risks

- PCI ID additions must be accurate because they control driver binding and platform callback selection.
- Firmware mode and mailbox command values are hardware ABI constants; changing them breaks firmware communication.
- `tb_nhi_ops` hooks run during sensitive PM and shutdown paths, so any new callback contract must preserve ordering with domain suspend/resume in `nhi.c`.

## Test and Build Signals

- Successful compilation of `nhi.c` and `nhi_ops.c` validates prototypes and PCI ID macro use.
- Runtime binding to expected NHI devices validates PCI ID coverage.
- Firmware mailbox users should observe expected command completion and mode decoding through `nhi_mailbox_cmd()` and `nhi_mailbox_mode()`.
