# Research: sources/linux/arch/mips/pci/pci-octeon.c

## Purpose
This file provides host-mode conventional PCI support for Cavium Octeon systems. It defines the unusual address encoding used by the Octeon PCI controller, initializes the host bridge, supplies config-space ops, maps board-specific interrupts, and applies platform-specific device initialization and error-reporting policy.

## Important APIs/data structures
- `union octeon_pci_address`: bitfield representation of Octeon PCI I/O/config addressing.
- `pcibios_map_irq()` and `octeon_pci_pcibios_map_irq()`: IRQ mapping hooks using board policies.
- `pcibios_plat_dev_init()`: late per-device setup for cacheline, latency, bridge controls, PCIe/AER capabilities.
- `octeon_read_config()` / `octeon_write_config()`: config-space accessors for `octeon_pci_ops`.
- `octeon_pci_initialize()`: low-level controller reset/configuration sequence.
- `struct pci_controller octeon_pci_controller` with Octeon-specific I/O and memory offsets.

## Control flow
The file exposes generic hooks first: `pcibios_map_irq()` dispatches to a board-specific function pointer, while `pcibios_plat_dev_init()` programs command/cacheline/latency settings and enables bridge/AER reporting. Interrupt routing defaults come from `octeon_get_pci_interrupts()` and `octeon_pci_pcibios_map_irq()`, which use board type or compatible string to decide swizzle strings. Config reads/writes build an Octeon XKPHYS-style address with bus/dev/fn/register fields and perform endian-aware `cvmx_read64_*` or `cvmx_write64_*` accesses. The initialization path `octeon_pci_initialize()` resets the bus, configures control/status CSRs, optionally enables large DMA BAR modes, enables the internal arbiter, tunes retry/latency behavior, and prints detected PCI mode/clock information.

## Dependencies
- Octeon CSR and board headers, including `cvmx-*` register definitions and `octeon_bootinfo`.
- Linux PCI core including PCIe capability helpers and AER extended capability constants.
- Generic MIPS PCI controller registration in code outside this file.

## Integration points
- Supplies core BIOS hooks used globally on Octeon conventional PCI builds.
- Expects an external user of `octeon_pci_initialize()` and `octeon_pci_controller` to register the controller.
- Exposes `octeon_pcibios_map_irq` as a board-overridable function pointer and uses board-type metadata from firmware.

## Risks
- The file contains extensive hardware tuning and CSR programming with little abstraction; errata or board-specific deviations are easy to mishandle.
- `pcibios_map_irq()` panics if `octeon_pcibios_map_irq` is unset, so initialization order is critical.
- `pcibios_plat_dev_init()` assumes extended capability writes are safe on all devices reporting AER/PCIe features.
- Large BAR and arbiter configuration depend on `octeon_dma_bar_type`, which must be set coherently elsewhere.

## Test/build signals
- Runtime `pr_notice()` output reports PCI/PCI-X mode and clock, providing direct bring-up signals.
- Device initialization should leave command, latency, bridge control, and AER registers enabled across discovered devices.
- Successful enumeration depends on valid board interrupt mapping strings and a non-panicking `octeon_pcibios_map_irq` pointer.
