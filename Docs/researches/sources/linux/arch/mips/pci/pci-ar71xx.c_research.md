# Research: sources/linux/arch/mips/pci/pci-ar71xx.c

## Purpose
Implements the AR71xx PCI host-controller driver, covering config-space accesses, local controller register programming, interrupt fanout, bus reset, and platform-driver registration.

## Important APIs/Data Structures
`struct ar71xx_pci_controller` stores MMIO base, parent IRQ, derived IRQ base, the embedded `pci_controller`, and I/O/memory resources. Important helpers are `ar71xx_pci_get_ble`, `ar71xx_pci_bus_addr`, `ar71xx_pci_check_error`, `ar71xx_pci_local_write`, `ar71xx_pci_set_cfgaddr`, and `ar71xx_pci_irq_init`. `ar71xx_pci_ops` and `ar71xx_pci_irq_chip` are the main kernel integration objects.

## Control Flow
Probe allocates controller state, maps resources, performs a controller reset, programs the host COMMAND register via the local config path, clears existing bus errors, initializes child IRQs and a chained parent IRQ handler, fills the `pci_controller`, and registers it. Config reads/writes compute a type-0 or type-1 bus address, program the config address/command registers with proper byte-lane-enable bits, and reject accesses when the controller reports PCI or AHB errors. The chained IRQ handler reads pending bits from reset registers and dispatches to one of four child IRQs.

## Dependencies
Depends on ATH79 reset/MMIO helpers, generic IRQ core APIs, and MIPS PCI controller registration.

## Integration Points
This is the complete AR71xx host-controller implementation. It is usually paired with OF-based IRQ mapping in `fixup-ath79.c`, but enumeration and interrupt-controller setup live here.

## Risks
Byte-lane enable handling is controller-specific and central to config correctness. Error reporting mixes PCI and AHB faults, so changes in register semantics would affect both enumeration and debugging. The IRQ fanout assumes a fixed ordering of DEV0/DEV1/DEV2/CORE lines.

## Test/Build Signals
Runtime signals are successful reset and controller registration, correct config access on root/subordinate buses, clean error recovery for absent devices, and working child IRQ dispatch through the chained handler.
