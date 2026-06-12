# Research: sources/linux/arch/mips/include/asm/mips-boards/msc01_pci.h

## Purpose
This header is the register and bitfield definition file for the MSC01 PCI host bridge/system controller. It exposes offsets, field encodings, absolute register macros, and raw read/write accessors used by board and PCI host code.

## Important APIs/data structures
- Register offset macros such as `MSC01_PCI_SC2PMBASL_OFS`, `MSC01_PCI_CFGADDR_OFS`, `MSC01_PCI_SWAP_OFS`.
- Field masks/shifts for ID, mapping windows, interrupt status/configuration, config cycles, BARs, and byte swapping.
- Raw access macros `MSC_WRITE(reg, data)` and `MSC_READ(reg, data)`.
- Base constants `MIPS_MSC01_PCI_REG_BASE`, `MIPS_SOCITSC_PCI_REG_BASE`, external `_pcictrl_msc`, and `MSC01_PCI_REG_BASE`.
- Absolute register macros like `MSC01_PCI_CFGADDR`, `MSC01_PCI_INTSTAT`, `MSC01_PCI_BAR0`.

## Control flow
The header encodes a standard host-bridge programming flow:
1. Platform code sets `_pcictrl_msc` to the mapped register base.
2. PCI setup code reads/writes the absolute register macros via `MSC_READ/MSC_WRITE`.
3. Config-address/data cycles, address windows, swapping, and interrupt status are managed using the provided field masks.

## Dependencies
- Requires `u32` and a correctly mapped `_pcictrl_msc`.
- Consumed by Malta and other MSC-based platform headers.

## Integration points
- MSC-based PCI host bridge initialization and config-space access.
- Malta port-base derivation (`get_msc_port_base()` reads `MSC01_PCI_SC2PIOBASL`).
- Interrupt and byte-swapping setup for PCI transactions.

## Risks
- Accessors use raw pointer dereferences rather than Linux MMIO helpers.
- Several absolute register macros for `HEAD12` through `HEAD15` all reference `HEAD11_OFS`, which appears suspicious and is a likely copy/paste hazard for consumers.
- The file mixes Malta-specific commentary with MSC-specific registers, making scope boundaries blurry.

## Test/build signals
- Build signal is successful inclusion in MSC PCI host code.
- Runtime signals are working PCI config cycles, correct address-window programming, and sane interrupt/error reporting on MSC-based boards.
