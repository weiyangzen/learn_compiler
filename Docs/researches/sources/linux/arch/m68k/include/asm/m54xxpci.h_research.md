# Research: sources/linux/arch/m68k/include/asm/m54xxpci.h

## Purpose
Defines the PCI host/arbiter register space and helper bitfield macros for ColdFire 547x/548x PCI support.

## Important APIs/Data Structures
- Exposes configuration, initiator, target, TX/RX FIFO, and arbiter register addresses rooted at `CONFIG_MBAR`.
- Provides helper macros such as `WXBTAR()`, `PCICAR_*`, `PCIIWCR_*`, `PACR_*`, and `PCICR1_*` for composing window and control-register values.

## Control Flow
- Pure register-definition header; PCI host-controller code writes these registers to create windows, issue config cycles, and manage DMA/FIFO engines.

## Dependencies
- Depends on `CONFIG_MBAR` being defined for the active platform.

## Integration Points
- Used by ColdFire PCI host-controller code, bus enumeration, and DMA-window setup for M54xx boards.

## Risks
- PCI address-window programming is fragile; wrong `WXBTAR()` parameters can alias host memory or misroute PCI transactions.
- The file assumes MBAR-based placement of the PCI core, so it is tightly tied to the 547x/548x integration model.

## Test/Build Signals
- Build signal is successful compilation of the PCI host driver using these constants.
- Runtime validation includes PCI config-space reads, window setup, DMA traffic, and interrupt/error reporting through the host bridge.
