# Research: sources/linux/drivers/uio/uio_netx.c

## Purpose
This file implements a PCI UIO driver for Hilscher NetX-based fieldbus cards, including native NetX/NetPLC devices and PLX 9030 bridge-based variants. It exposes the card dual-port memory to userspace and provides a small kernel interrupt handler that masks device interrupts before notifying the UIO core.

## Important APIs and Data Structures
The driver is organized around `struct uio_info`, `struct pci_driver`, and a fixed PCI ID table. `netx_handler()` reads the dual-port-memory interrupt enable and status registers, tests them against `DPM_HOST_INT_MASK`, and clears `DPM_HOST_INT_GLOBAL_EN` to stop interrupt delivery. `netx_pci_probe()` selects BAR 0 for Hilscher NetX/NetPLC devices and BAR 2 for PLX bridge variants, maps it with `ioremap()`, fills `info->mem[0]`, and registers the UIO device.

## Control Flow
PCI core calls `netx_pci_probe()` after an ID match. Probe allocates `uio_info`, enables the PCI function, claims regions, maps the chosen BAR, disables all device interrupts, registers UIO, and stores driver data. On interrupt, the handler validates device ownership and masks global interrupts. Remove disables interrupts, unregisters UIO, releases PCI resources, disables the device, and unmaps BAR memory.

## Dependencies
The file depends on PCI device management, MMIO helpers, UIO core registration, and Hilscher/PLX PCI IDs. Userspace is expected to handle the device protocol and re-enable device-level interrupts after acknowledging causes.

## Integration Points
The module registers as the `netx` PCI driver and exposes `/dev/uio*` plus sysfs UIO maps. It integrates with the UIO core through `uio_register_device()` and with PCI hotplug through `module_pci_driver()`.

## Risks
Probe collapses most failures to `-ENODEV`, reducing diagnostics. BAR mapping uses manual `ioremap()` and requires every failure/remove path to unmap. Interrupt correctness depends on the mapped register layout and on userspace clearing interrupt causes before re-enabling.

## Test and Build Signals
Build coverage requires UIO and PCI support. Runtime signals include successful binding to the listed PCI IDs, a valid UIO memory map for the selected BAR, interrupts counted only when enable/status overlap, and clean unbind with no leaked PCI regions or mappings.
