# Research: sources/linux/drivers/usb/roles/intel-xhci-usb-role-switch.c

## Purpose
This platform driver registers an Intel xHCI USB role switch for ACPI x86 systems where hardware routes a port between xHCI host and DWC3 gadget roles.

## Important APIs/Data Structures
`struct intel_xhci_usb_data` stores the device, registered `usb_role_switch`, MMIO base, and whether software-switch bits should be set. Register definitions cover `DUAL_ROLE_CFG0`, `DUAL_ROLE_CFG1`, ID pin, VBUS valid, software switch enable, DRD mode fields, and `HOST_MODE`.

## Control Flow
Probe allocates private data, maps the first MMIO resource, registers a software node, fills `usb_role_switch_desc`, registers the role switch, and enables runtime PM. `intel_xhci_usb_set_role()` takes the ACPI global lock, resumes the device, updates CFG0 according to none/host/device role, releases the lock, then polls CFG1 until `HOST_MODE` matches the requested host state or a one-second timeout expires. `get_role()` reads CFG0 and decodes ID/VBUS bits. Remove disables runtime PM and unregisters the switch and software node reference.

## Dependencies
The driver depends on ACPI global locking, platform resources, runtime PM, MMIO accessors, software nodes, and the USB role-switch class. Kconfig restricts it to `ACPI && X86`.

## Integration Points
It registers a role switch with userspace control enabled, so class sysfs and USB-role consumers can drive role changes. The software node supplies an fwnode for role-switch discovery. Platform matching uses the `intel_xhci_usb_sw` platform-device name.

## Risks
Role changes race with firmware AML on some systems, which is why the ACPI global lock is used; failures to acquire the lock produce `-EIO`. Polling treats non-host roles as successful when `HOST_MODE` clears, so device and none share the same confirmation condition. `sw_switch_disable` changes whether DRD mode and switch-enable bits are written, making firmware quirks part of correctness.

## Test/Build Signals
Compile under `CONFIG_USB_ROLES_INTEL_XHCI`. Runtime validation should show successful MMIO mapping, role-switch sysfs registration, role transitions completing before `DUAL_ROLE_CFG1_POLL_TIMEOUT`, and no timeout warnings during host/device toggles.
