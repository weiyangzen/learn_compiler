# Research: sources/linux/arch/arm/mach-orion5x/Kconfig

## Purpose
Build-time feature matrix for `mach-orion5x`. It declares the top-level architecture option, DT support switch, and each supported board/machine selection together with dependency/select logic.

## Important APIs/Data Structures
The file is mostly declarative; the important surface is the static constants and registration metadata it contributes.

## Control Flow
Control flow is purely build-time. `ARCH_ORION5X` gates the whole directory, `ARCH_ORION5X_DT` turns on DT-specific infrastructure, and individual `MACH_*` symbols pull in per-board objects and dependencies such as `I2C_BOARDINFO` or `ATAGS`.

## Dependencies
Depends on kernel Kconfig infrastructure plus symbols such as `ARCH_MULTI_V5`, `CPU_LITTLE_ENDIAN`, `ATAGS`, and `I2C_BOARDINFO`. It also selects common subsystems like `MVEBU_MBUS`, `ORION_IRQCHIP`, `ORION_TIMER`, `PINCTRL_ORION`, and `PLAT_ORION_LEGACY`.

## Integration Points
Its integration surface is the build system rather than a runtime call graph.

## Risks
No special algorithmic risk stands out, but this machine-layer code still has high blast radius because it runs during boot and hardware bring-up.

## Test/Build Signals
## Test/build signals
defines the configuration knobs that decide whether these sources build at all.
