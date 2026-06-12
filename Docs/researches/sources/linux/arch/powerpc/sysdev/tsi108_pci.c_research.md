# Research: sources/linux/arch/powerpc/sysdev/tsi108_pci.c

## Purpose
Implements direct PCI configuration access and cascaded PCI INTx interrupt handling for the Tundra TSI108 host bridge.

## Important APIs/Data Structures
Major APIs are `tsi108_direct_read_config()`, `tsi108_direct_write_config()`, `tsi108_clear_pci_error()`, `tsi108_clear_pci_cfg_error()`, `tsi108_setup_pci()`, `tsi108_pci_int_init()`, and `tsi108_irq_cascade()`. Important global state includes the config-space virtual/physical bases, the mapped CSR virtual base, and the legacy-style IRQ domain `pci_irq_host`.

## Control Flow
`tsi108_setup_pci()` ioremaps the PCI config window, allocates a `pci_controller`, installs direct `pci_ops`, derives the bus range from DT, and hands bridge ranges to the generic PCI OF parser. Config reads use a fault-tolerant inline assembly wrapper to safely load from the config window and then return little-endian values. Error helpers clear bridge and PCI status when config cycles trigger faults. For interrupts, `tsi108_pci_int_init()` creates a legacy IRQ domain and initializes the PCI interrupt router block. The chained path `tsi108_irq_cascade()` reads pending PCI INTA-D state from bridge registers, resolves a child IRQ number, dispatches it, and EOIs the parent chip.

## Dependencies
Depends on PowerPC PCI host-bridge infrastructure, OF resource parsing, TSI108 CSR access helpers defined elsewhere, generic IRQ domains, and MMIO/endianness primitives.

## Integration Points
This file is the PCI-host and cascaded-INTx glue for TSI108 systems. It integrates with generic PCI enumeration, with TSI108 register helpers, and with a parent MPIC or similar interrupt controller through chained IRQ handling.

## Risks
The file uses several globals and fixed assumptions about bridge register layout. `pci_irq_host_map()` manipulates IRQs by absolute numbers in the legacy range instead of using the passed `virq`, which is intentional for the legacy domain but fragile. Direct config reads rely on exception-table recovery, so subtle platform MMU issues can surface here first.

## Test/Build Signals
There are no self-tests. Runtime signals are successful bridge enumeration, stable config-space access without lingering PCI errors, and correct nested dispatch of PCI INTA-D interrupts.
