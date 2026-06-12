# Research: sources/linux/drivers/net/can/c_can/c_can_pci.c

## Purpose
This file is the PCI bus wrapper for the Bosch C_CAN/D_CAN common core. It discovers supported PCI devices, maps BAR resources, configures register access alignment, sets CAN clock metadata, and registers the common C_CAN netdevice.

## Important APIs/data structures
`struct c_can_pci_data` describes each supported PCI variant: IP type, message-object count, register alignment mode, clock frequency, BAR number, and optional reset callback. Supported entries include STMicro STA2X11 and Intel PCH CAN.

Register accessor functions cover 16-bit aligned, 32-bit aligned, and native 32-bit register windows. `c_can_pci_reset_pch()` toggles the Intel PCH software reset register.

## Control flow
Probe enables the PCI device, requests regions, tries MSI, maps the configured BAR, allocates a common C_CAN netdev, fills `struct c_can_priv` with base address, device pointer, IRQ, clock frequency, register map, register callbacks, type, and optional reset hook, then calls `register_c_can_dev()`. Remove unregisters and frees the common netdev, unmaps BAR space, disables MSI, releases regions, and disables the PCI device.

## Dependencies
The wrapper depends on PCI, MMIO accessors, SocketCAN allocation from the common C_CAN core, and device IDs from PCI headers plus the local PCH ID.

## Integration points
The PCI device table binds hardware to `c_can_pci_data`. The wrapper consumes exported helpers from `c_can_main.c` and local definitions from `c_can.h`. Kconfig `CAN_C_CAN_PCI` and `c_can/Makefile` control compilation.

## Risks
Register alignment must match the device; wrong callbacks corrupt register access. MSI enable failure is tolerated, but cleanup must call `pci_disable_msi()` safely. Clock frequency is hardcoded in table data, so inaccurate values break bit timing. The PCH reset hook is wired through the common RAMINIT callback shape even though it is a PCI soft reset.

## Test/build signals
Build signals include `CONFIG_CAN_C_CAN_PCI` with PCI enabled. Runtime signals include probing supported PCI IDs, MSI and non-MSI operation, BAR mapping, bit timing based on table frequency, TX/RX through the common core, reset on open, and clean remove/unbind.
