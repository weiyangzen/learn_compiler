# Research: sources/linux/drivers/misc/mchp_pci1xxxx/mchp_pci1xxxx_gp.c

## Purpose
This is the parent PCI driver for Microchip PCI1XXXX GP devices. It enables the PCI function and publishes two auxiliary devices: one for OTP/EEPROM nvmem access and one for GPIO/IRQ control.

## Important APIs/Data Structures
`struct aux_bus_device` stores two `auxiliary_device_wrapper` pointers. The wrappers carry `struct auxiliary_device` plus `gp_aux_data_type` containing IRQ and MMIO region metadata. A global IDA allocates auxiliary device IDs. The PCI ID table matches vendor `0x1055` and device IDs `0xA005` through `0xA055`.

## Control Flow
`gp_aux_bus_probe()` enables the PCI device, allocates parent state, creates the OTP/E2P auxiliary child, initializes/adds it, allocates the GPIO child, allocates one PCI IRQ vector, stores the IRQ in GPIO platform data, initializes/adds the GPIO child, then records drvdata and sets bus mastering. Error labels unwind auxiliary devices, IDs, and allocations. `gp_aux_bus_remove()` deletes and uninitializes both auxiliary children.

## Dependencies
It depends on PCI managed enablement, auxiliary bus APIs, IDA allocation, IRQ vector allocation, and the shared header for auxiliary payload layout.

## Integration Points
Child names `gp_otp_e2p` and `gp_gpio` are matched by the auxiliary drivers in `mchp_pci1xxxx_otpe2p.c` and `mchp_pci1xxxx_gpio.c`.

## Risks
The GPIO child relies on IRQ vector allocation succeeding. The region length stores `pci_resource_end()` rather than a size, so child drivers use fixed lengths for mapping.

## Test/Build Signals
Probe success should produce auxiliary devices named under `mchp_pci1xxxx_gp`. Remove should unbind both children cleanly. Build requires `CONFIG_GP_PCI1XXXX`.
