# Research: sources/linux/arch/arm/mach-orion5x/bridge-regs.h

## Purpose
Register-offset header for the Orion5x CPU bridge and timer block. It is the low-level naming layer used by restart, IRQ, timer, and watchdog paths.

## Important APIs/Data Structures
Notable constants/macros: `__ASM_ARCH_BRIDGE_REGS_H`, `CPU_CONF`, `CPU_CTRL`, `RSTOUTn_MASK`, `RSTOUTn_MASK_PHYS`, `CPU_SOFT_RESET`, `BRIDGE_CAUSE`, `POWER_MNG_CTRL_REG`.

## Control Flow
This header has no direct runtime path. Its control impact comes from the declarations and constants it exports to sibling C/assembly files, so drift between this contract and its consumers would surface at compile time or as low-level hardware misconfiguration.

## Dependencies
Direct include dependencies: `orion5x.h`. These headers show the main coupling points for this file: Linux core facilities, SoC register descriptions, and sibling machine-layer APIs.

## Integration Points
Consumers are sibling machine files that include this header for constants, prototypes, or exported static-data declarations.

## Risks
The main hazard is stale static data: mismatched offsets, masks, or ids silently misconfigure hardware.

## Test/Build Signals
## Test/build signals
compile validation mainly comes from inclusion by sibling sources rather than dedicated tests.
