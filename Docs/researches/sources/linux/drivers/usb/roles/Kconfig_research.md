# Research: sources/linux/drivers/usb/roles/Kconfig

## Purpose
This Kconfig fragment defines configuration switches for the USB role-switch subsystem and its Intel xHCI role-switch implementation.

## Important APIs/Data Structures
`config USB_ROLE_SWITCH` is the top-level tristate that builds the role class module as `roles.ko`. Inside that dependency block, `config USB_ROLES_INTEL_XHCI` enables the Intel xHCI USB role switch driver and depends on `ACPI && X86`.

## Control Flow
Kconfig presents `USB_ROLE_SWITCH` first. If it is disabled, the Intel role-switch option is hidden. If enabled as built-in or module, `USB_ROLES_INTEL_XHCI` can be selected on ACPI-capable x86 builds and controls whether the Intel platform driver is compiled.

## Dependencies
The role-switch class itself has no explicit dependency in this file. The Intel driver has architecture and firmware dependencies on ACPI and x86, matching its use of ACPI global locking and Intel SoC registers.

## Integration Points
The symbols map directly to `drivers/usb/roles/Makefile`: `USB_ROLE_SWITCH` builds `roles.o` from `class.o`, and `USB_ROLES_INTEL_XHCI` builds `intel-xhci-usb-role-switch.o`.

## Risks
The help text frames role switching broadly, but enabling the class alone does not provide hardware policy; a platform or controller driver must register a switch. The Intel option is intentionally unavailable outside ACPI x86, so non-x86 dual-role platforms need other providers.

## Test/Build Signals
Configuration tests should verify `roles.ko` is produced for `USB_ROLE_SWITCH=m`, built-in linkage works for `=y`, and Intel role-switch compilation is gated by both `ACPI` and `X86`.
