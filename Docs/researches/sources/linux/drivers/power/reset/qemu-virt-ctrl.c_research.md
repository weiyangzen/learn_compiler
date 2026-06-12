# Research: sources/linux/drivers/power/reset/qemu-virt-ctrl.c

## Purpose
Implements poweroff and restart support for QEMU virt machine system controller devices.

## Important APIs/Data Structures
`struct qemu_virt_ctrl` holds the mapped control register base. Important functions are `virt_ctrl_write32`, `qemu_virt_ctrl_power_off`, `qemu_virt_ctrl_restart`, `qemu_virt_ctrl_reboot_notify`, and `qemu_virt_ctrl_probe`.

## Control Flow
Probe maps the controller MMIO region and registers managed sys-off handlers for poweroff and restart plus reboot notification as needed. The callbacks write command values to the QEMU control register to request host-side shutdown or reset.

## Dependencies
Depends on platform devices, MMIO access, platform ID matching, and sys-off/reboot frameworks.

## Integration Points
Selected by `POWER_RESET_QEMU_VIRT_CTRL`; it provides a virtualization-specific control path for QEMU virt machines.

## Risks
The implementation is useful only when the virtual machine exposes the expected controller. Command values are hypervisor ABI, so mismatches produce no shutdown. Because it targets virtual hardware, behavior depends on QEMU version/configuration.

## Test/Build Signals
Build with `HAS_IOMEM`. Tests should boot a QEMU virt machine with the controller, trigger `poweroff` and `reboot`, and verify the VM exits or resets as expected.
