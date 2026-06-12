# Research: sources/linux/arch/mips/pci/pci-bcm1480.c

## Purpose
Implements native PCI-X host support for BCM1480/1x80 systems, including config-space access through a large remapped window and controller/resource registration.

## Important APIs/Data Structures
Important exports are `bcm1480_pci_ops`, `bcm1480_controller`, `bcm1480_pcibios_init`, `pcibios_map_irq`, and `pcibios_plat_dev_init`. State includes `cfg_space` and `bcm1480_bus_status`, which tracks host vs device mode and whether the bus is usable.

## Control Flow
Init sets `PCI_PROBE_ONLY`, adjusts global min I/O and memory boundaries, remaps the 16 MB config window, checks firmware/system configuration to determine host or device mode, verifies that bus mastering is enabled, turns on the bridge’s ExpMemEn bit, maps PCI I/O space into kernel virtual address space, and registers the controller. Config reads/writes then use the remapped window directly, returning all ones for disallowed accesses.

## Dependencies
Depends on Broadcom SiByte system configuration registers, board constants, raw I/O helpers, and generic PCI controller registration.

## Integration Points
This file is the BCM1480 native PCI host implementation and pairs with the SB1250-family fixups for DMA/timeout quirks when relevant. Its `pcibios_map_irq` hook gives all pins a simple linear mapping onto BCM1480 PCI interrupt lines.

## Risks
The implementation assumes firmware has already assigned resources and, in host mode, initialized the bus sufficiently. Device-mode gating is simple and effectively hides bus 0. The large `ioremap` of config space is also architecture-specific and could be fragile in constrained environments.

## Test/Build Signals
Runtime signals include successful detection of host mode, no “bus is not initialized” warning, working config access through the mapped window, and correct IRQ numbering for INTA-D pins.
