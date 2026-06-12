# Research: sources/linux/drivers/pci/controller/pci-aardvark.c

## Purpose
This file implements the Marvell Armada 3700 Aardvark PCIe root-complex driver. It handles hardware setup, link training, outbound windows, non-ECAM PIO config transactions, emulated root bridge config space, INTx/MSI/PME/AER interrupt domains, PHY and PERST# handling, probe, and remove.

## Important APIs and Data Structures
`struct advk_pcie` stores platform state, MMIO base, outbound window descriptors, root-port/INTx/MSI IRQ domains, IRQ chips and locks, MSI bitmap, link generation, bridge emulation state, optional reset GPIO, and PHY. The driver uses `pci_bridge_emul_ops` to emulate root bridge config space and `advk_pcie_ops` for downstream config reads/writes. MSI integration uses `advk_msi_parent_ops` and `advk_msi_domain_ops`.

## Control Flow
Probe allocates a host bridge, precomputes outbound windows from bridge resources, maps registers, requests the shared IRQ, gets optional reset GPIO and PHY, selects max link speed, initializes hardware, initializes the emulated bridge, creates INTx/MSI/root-port IRQ domains, assigns PCI ops, and calls `pci_host_probe()`. Hardware setup configures reference clock, RC mode, vendor/class workarounds, device control, MSI address, interrupt masks, default outbound memory behavior, PIO bypass, outbound windows, and link training. Downstream config access uses PIO registers with retry handling for RRS. Remove tears down the PCI bus, disables command/MSI/interrupts/windows/link training, cleans domains and bridge emulation, asserts PERST#, and powers down the PHY.

## Dependencies
The driver depends on PCI host bridge APIs, PCI bridge emulation, irqdomain and MSI library support, GPIO descriptors, PHY APIs, OF PCI/resource parsing, ECAM offset macros, and Aardvark-specific register layout.

## Integration Points
It binds to `marvell,armada-3700-pcie`. The PCI core uses the driver's custom config ops and `map_irq`. Root-bus config space is emulated through `pci-bridge-emul`, while downstream config is performed by Aardvark PIO transactions. INTx maps through a child interrupt-controller node; MSI uses the controller's MSI status registers.

## Risks
PIO transfers can hang the controller if issued while link-down, so the driver aggressively validates link state and previous PIO completion. Outbound windows require power-of-two, aligned regions of at least 64 KiB; invalid DT ranges fail probe. Bridge emulation must stay consistent with hardware bits for SERR, bus reset, PCIe link status, and AER registers. MSI message address uses `virt_to_phys(pcie)`, matching controller expectations but unusual compared with allocated MSI pages.

## Test and Build Signals
Build signals include successful compilation with bridge emulation, MSI parent domain support, PHY, GPIO, and OF PCI. Runtime signals include link-up logs, successful PIO config reads/writes, bridge emulation exposing sane root-port capabilities, INTx/MSI delivery, PME/AER root-port interrupts, and clean remove with bus teardown.
