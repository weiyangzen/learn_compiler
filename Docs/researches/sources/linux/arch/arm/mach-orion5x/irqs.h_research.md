# Research: sources/linux/arch/arm/mach-orion5x/irqs.h

## Purpose
IRQ-number allocation header for Orion5x. It gives stable interrupt IDs for bridge, GPIO ranges, PCIe/PCI, USB, Ethernet, XOR, SATA, and GPIO cascades.

## Important APIs/Data Structures
Notable constants/macros: `__ASM_ARCH_IRQS_H`, `IRQ_ORION5X_BRIDGE`, `IRQ_ORION5X_DOORBELL_H2C`, `IRQ_ORION5X_DOORBELL_C2H`, `IRQ_ORION5X_UART0`, `IRQ_ORION5X_UART1`, `IRQ_ORION5X_I2C`, `IRQ_ORION5X_GPIO_0_7`.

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
