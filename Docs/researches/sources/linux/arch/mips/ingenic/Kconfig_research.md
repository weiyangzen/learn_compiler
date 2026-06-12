# Research: sources/linux/arch/mips/ingenic/Kconfig

## Purpose
Defines the board-selection menu for Ingenic MIPS systems and binds each board choice to the SoC-family symbols and CPU capability flags required by that hardware.

## Important APIs/Data Structures
Key configuration symbols are `MACH_INGENIC_GENERIC`, the board options such as `JZ4740_QI_LB60` and `JZ4780_CI20`, and the underlying SoC selectors `MACH_JZ4725B`, `MACH_JZ4740`, `MACH_JZ4770`, `MACH_JZ4780`, `MACH_X1000`, and `MACH_X1830`.

## Control Flow
A `choice` block exposes mutually exclusive board selections, each board selects a SoC symbol, and each SoC symbol in turn selects CPU/cache/highmem capabilities needed elsewhere in the MIPS tree.

## Dependencies
Depends on the outer `MACH_INGENIC_SOC` machinery and on architecture-wide Kconfig symbols such as `SYS_HAS_CPU_MIPS32_R1`, `SYS_HAS_CPU_MIPS32_R2`, `MIPS_CPU_SCACHE`, and `SYS_SUPPORTS_HIGHMEM`.

## Integration Points
Integrated into top-level MIPS platform configuration. The resulting symbols drive board object selection, DT/platform code, and generic MM/cache assumptions during the kernel build.

## Risks
Bad selects here can produce kernels that compile but boot with the wrong cache or MM assumptions for a chosen Ingenic board. Because the board menu is mutually exclusive, defaults also matter for automated configs.

## Test/Build Signals
Build signal is successful `oldconfig`/`defconfig` resolution and expected object selection in the MIPS build. Runtime evidence comes from board boot testing on the named Ingenic systems.
