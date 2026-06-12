# Research: sources/linux/arch/arm/mach-mv78xx0/irqs.h

## Purpose
This header centralizes machine-local constants, macros, and declarations used by the `mach-mv78xx0` platform code. It provides compile-time contracts for address maps, register layouts, helper APIs, or inter-file interfaces rather than executing runtime logic by itself.

## Important APIs/Data Structures
- Key local interfaces: macros/constants `__ASM_ARCH_IRQS_H`, `IRQ_MV78XX0_ERR`, `IRQ_MV78XX0_SPI`, `IRQ_MV78XX0_I2C_0`, `IRQ_MV78XX0_I2C_1`, `IRQ_MV78XX0_IDMA_0`, `IRQ_MV78XX0_IDMA_1`, `IRQ_MV78XX0_IDMA_2`

## Control Flow
There is no direct runtime flow in this header. Runtime behavior appears when other machine files include these macros or prototypes and then use them to access registers, branch to helpers, or share data contracts.

## Dependencies
The file has no explicit include dependencies of its own, so its main dependencies are the Kconfig and Kbuild infrastructure that consumes it.

## Integration Points
Its integration point is mainly as a local include or compilation unit for the surrounding machine directory.

## Risks
Because the file defines shared constants and declarations, the main risks are stale register offsets, mismatched macro semantics between C and assembly users, and hidden coupling that propagates breakage across multiple machine files.

## Test/Build Signals
- No self-tests are defined in the file; validation depends on successful compile, link, and platform boot behavior on matching hardware
