# Research: sources/linux/drivers/i2c/busses/i2c-amd-mp2-pci.c

## Purpose
This PCI driver owns the AMD MP2 I2C controller's PCI function, MMIO mailbox registers, IRQ, runtime PM setup, and the shared command/event path used by platform I2C adapters.

## Important APIs/Data Structures
`struct amd_mp2_dev` stores the PCI device, MMIO base, two bus callbacks, mailbox mutex, probing flag, and IRQ. The file exports `amd_mp2_bus_enable_set()`, `amd_mp2_rw()`, `amd_mp2_process_event()`, `amd_mp2_rw_timeout()`, `amd_mp2_register_cb()`, `amd_mp2_unregister_cb()`, and `amd_mp2_find_device()`.

## Control Flow
Platform adapters call exported helpers to lock the shared C2P mailbox, fill command bitfields, optionally write inline data or DMA address, and write the bus-specific command register. The PCI IRQ handler scans both P2C event registers, clears them, disables interrupt generation, stores the event, and invokes the registered completion callback. Completion processing validates response/status, copies inline read data, marks command success, clears `reqcmd`, and unlocks the mailbox.

## Dependencies
The driver depends on PCI, DMA mask setup, MMIO BAR 2, IRQ allocation, runtime PM, exported header definitions, and callbacks registered by the MP2 platform driver.

## Integration Points
`CONFIG_I2C_AMD_MP2` builds this file together with `i2c-amd-mp2-plat.c`. ACPI platform adapters find this PCI device through `amd_mp2_find_device()` and register per-bus callbacks.

## Risks
The C2P mailbox is shared across two adapters, so every timeout or event path must unlock exactly once. Event validation checks length and slave address, but invalid firmware responses still collapse to transfer failure. `amd_mp2_find_device()` assumes one MP2 PCI device per system.

## Test/Build Signals
Build with `CONFIG_I2C_AMD_MP2`. Runtime signals include PCI probe logging, IRQ allocation, callback registration for bus 0/1, successful enable/read/write/disable events, timeout cleanup through `amd_mp2_rw_timeout()`, and suspend/resume callbacks for registered buses.
