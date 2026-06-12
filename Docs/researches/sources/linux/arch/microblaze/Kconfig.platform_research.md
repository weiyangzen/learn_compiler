# Research: sources/linux/arch/microblaze/Kconfig.platform

## Purpose
This Kconfig file defines configuration switches for `sources/linux/arch/microblaze`. It determines which architecture features, defaults, and dependent code paths are visible to the Linux configuration system.

## Important APIs/Data Structures
Configuration symbols: OPT_LIB_FUNCTION, OPT_LIB_ASM, KERNEL_BASE_ADDR, XILINX_MICROBLAZE0_FAMILY, XILINX_MICROBLAZE0_USE_MSR_INSTR, XILINX_MICROBLAZE0_USE_PCMP_INSTR, XILINX_MICROBLAZE0_USE_BARREL, XILINX_MICROBLAZE0_USE_DIV, XILINX_MICROBLAZE0_USE_HW_MUL, XILINX_MICROBLAZE0_USE_FPU, XILINX_MICROBLAZE0_HW_VER.

## Control Flow
`menuconfig`/`config` parsing exposes symbols in order, beginning with OPT_LIB_FUNCTION, OPT_LIB_ASM, KERNEL_BASE_ADDR, XILINX_MICROBLAZE0_FAMILY, XILINX_MICROBLAZE0_USE_MSR_INSTR, XILINX_MICROBLAZE0_USE_PCMP_INSTR, XILINX_MICROBLAZE0_USE_BARREL, XILINX_MICROBLAZE0_USE_DIV, and 3 more. The practical control effect is enabling or disabling downstream compilation paths.

## Dependencies
Dependencies are configuration-level: selects, defaults, and sourced fragments control whether later architecture code becomes buildable.

## Integration Points
Integration occurs through `make menuconfig`/`oldconfig` and by feeding symbols into surrounding `#ifdef` and Kbuild expressions.

## Risks
Configuration drift is the main risk: invalid defaults or stale dependency chains can make platform code compile in the wrong combinations or hide required options from users.

## Test/Build Signals
Build visibility is driven by configuration symbols such as OPT_LIB_FUNCTION, OPT_LIB_ASM, KERNEL_BASE_ADDR, XILINX_MICROBLAZE0_FAMILY, XILINX_MICROBLAZE0_USE_MSR_INSTR, XILINX_MICROBLAZE0_USE_PCMP_INSTR, XILINX_MICROBLAZE0_USE_BARREL, XILINX_MICROBLAZE0_USE_DIV, XILINX_MICROBLAZE0_USE_HW_MUL, XILINX_MICROBLAZE0_USE_FPU, and 1 more. The file has no executable tests; its signal comes from `oldconfig/menuconfig` behavior and from whether dependent objects become visible to Kbuild in the intended configurations.
