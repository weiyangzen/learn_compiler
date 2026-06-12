# Research: sources/linux/arch/arm/mach-orion5x/mpp.h

## Purpose
Pin-multiplexing definition header for Orion5x MPPs. It encodes each selectable function, per-SoC availability mask, and exposes symbolic lists that board files pass into `orion5x_mpp_conf()`.

## Important APIs/Data Structures
Notable callable symbols: `orion5x_mpp_conf`.
Notable constants/macros: `__ARCH_ORION5X_MPP_H`, `MPP`, `MPP_F5181_MASK`, `MPP_F5182_MASK`, `MPP_F5281_MASK`, `MPP0_UNUSED`, `MPP0_GPIO`, `MPP0_PCIE_RST_OUTn`.

## Control Flow
This header has no direct runtime path. Its control impact comes from the declarations and constants it exports to sibling C/assembly files, so drift between this contract and its consumers would surface at compile time or as low-level hardware misconfiguration.

## Dependencies
Few explicit include dependencies; the file is mostly standalone declarations/data.

## Integration Points
Consumers are sibling machine files that include this header for constants, prototypes, or exported static-data declarations.

## Risks
The main hazard is stale static data: mismatched offsets, masks, or ids silently misconfigure hardware.

## Test/Build Signals
## Test/build signals
compile validation mainly comes from inclusion by sibling sources rather than dedicated tests.
