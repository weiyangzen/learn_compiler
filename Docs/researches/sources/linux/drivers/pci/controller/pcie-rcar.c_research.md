# Research: sources/linux/drivers/pci/controller/pcie-rcar.c

## Purpose
This file provides common low-level helpers for Renesas R-Car PCIe controller drivers. It centralizes MMIO register access, masked register updates, PHY/data-link polling, and inbound/outbound address-window programming shared by host and endpoint style code.

## Important APIs/Data Structures
The public helpers are `rcar_pci_write_reg()`, `rcar_pci_read_reg()`, `rcar_rmw32()`, `rcar_pcie_wait_for_phyrdy()`, `rcar_pcie_wait_for_dl()`, `rcar_pcie_set_outbound()`, and `rcar_pcie_set_inbound()`. All operate on `struct rcar_pcie`, which carries the device pointer and register base as declared in `pcie-rcar.h`.

## Control Flow
MMIO access is direct `writel()`/`readl()` against `pcie->base + reg`. `rcar_rmw32()` aligns an arbitrary byte offset to a 32-bit register, shifts the caller-provided mask/data into the correct byte lane, and writes the merged value back. PHY readiness polls `PCIEPHYSR.PHYRDY` with millisecond sleeps, while data-link readiness polls `PCIETSTR.DATA_LINK_ACTIVE` with microsecond delays. Outbound setup disables the selected PAR window, computes a 128-byte-unit mask, programs PCI address lower/upper registers, then enables memory or I/O decoding. Inbound setup writes paired lower/upper local and PCI addresses and mask flags, with optional root-port address programming when `host` is true.

## Dependencies
The helpers depend on register constants and bit definitions from `pcie-rcar.h`, Linux PCI resource helpers, delay APIs, and generic size/bit macros. `rcar_pcie_set_outbound()` consumes `struct resource_entry` windows created by the PCI host bridge parser.

## Integration Points
`pcie-rcar-host.c` uses these routines for config setup, link bring-up, DMA inbound ranges, and bridge window programming. The helper signatures are exported through the local header rather than global symbol exports, so integration is source-level within the R-Car controller family.

## Risks
Window mask programming assumes power-of-two rounding and hardware-specific alignment; oversized or oddly aligned resources can overmap unless callers split ranges correctly. `rcar_rmw32()` expects the mask and data to be byte-lane-sized before shifting, so misuse can corrupt neighboring fields. Link and PHY wait loops use fixed timeouts, which may be too short for marginal boards or too long for failure paths.

## Test/Build Signals
Compile signals are missing prototypes or register constants in `pcie-rcar.h`. Runtime validation is indirect: host probe should complete, link training should pass the PHY/data-link waits, PCI resources should decode correctly, and DMA to inbound-mapped memory should work.
