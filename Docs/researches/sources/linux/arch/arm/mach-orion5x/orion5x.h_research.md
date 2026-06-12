# Research: sources/linux/arch/arm/mach-orion5x/orion5x.h

## Purpose
Top-level memory map and device-ID header for Orion5x. It assigns physical/virtual windows, register block addresses, per-device base constants, and revision IDs used across the entire machine directory.

## Important APIs/Data Structures
Notable constants/macros: `__ASM_ARCH_ORION5X_H`, `ORION5X_REGS_PHYS_BASE`, `ORION5X_REGS_VIRT_BASE`, `ORION5X_REGS_SIZE`, `ORION5X_PCIE_IO_PHYS_BASE`, `ORION5X_PCIE_IO_BUS_BASE`, `ORION5X_PCIE_IO_SIZE`, `ORION5X_PCI_IO_PHYS_BASE`.

## Control Flow
This header has no direct runtime path. Its control impact comes from the declarations and constants it exports to sibling C/assembly files, so drift between this contract and its consumers would surface at compile time or as low-level hardware misconfiguration.

## Dependencies
Direct include dependencies: `irqs.h`. These headers show the main coupling points for this file: Linux core facilities, SoC register descriptions, and sibling machine-layer APIs.

## Integration Points
Consumers are sibling machine files that include this header for constants, prototypes, or exported static-data declarations.

## Risks
The main hazard is stale static data: mismatched offsets, masks, or ids silently misconfigure hardware.

## Test/Build Signals
## Test/build signals
compile validation mainly comes from inclusion by sibling sources rather than dedicated tests.
