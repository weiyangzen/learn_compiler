# Research: sources/linux/arch/arm/mach-davinci/da8xx.h

## Purpose
This header provides machine-local declarations, register constants, and compile-time contracts for neighboring `mach-davinci` sources.

## Important APIs/Data Structures
Named data structures: `regmap`.
Notable constants/macros: `__ASM_ARCH_DAVINCI_DA8XX_H`, `DA8XX_CP_INTC_BASE`, `DA8XX_CP_INTC_SIZE`, `DA8XX_CP_INTC_VIRT`, `DA8XX_SYSCFG0_BASE`, `DA8XX_SYSCFG0_VIRT`, `DA8XX_JTAG_ID_REG`, `DA8XX_HOST1CFG_REG`, `DA8XX_CHIPSIG_REG`, `DA8XX_CFGCHIP0_REG`, `DA8XX_CFGCHIP1_REG`, `DA8XX_CFGCHIP2_REG`, and 21 more..

## Control Flow
The main flow gathers suspend context, programs PMU/clock/DDR state, enters a low-power primitive or secure firmware call, and restores boot vectors, cache state, and wake masks on resume.

## Dependencies
Direct code dependencies: `linux/dma-mapping.h`, `linux/platform_device.h`, `linux/videodev2.h`, `linux/reboot.h`, `linux/regmap.h`, `hardware.h`, `pm.h`, `media/davinci/vpif_types.h`.
The file also depends on generic ARM machine infrastructure and sibling `mach-davinci` sources that provide the helpers or declarations referenced by its local includes.

## Integration Points
This file integrates mainly by being compiled into the machine family and included or invoked by adjacent support files.

## Risks
- Suspend paths are brittle because resume requires exact save/restore ordering across PMU, cache, firmware, and wake-up state.
- Header drift is risky because register definitions and prototypes are shared contracts; one stale macro can break multiple translation units.

## Test/Build Signals
Build signal: correctness is inferred indirectly from successful compilation of includers and runtime behavior of the constants/prototypes defined here.
No standalone unit tests are defined in this file; the closest signals are architecture build success and hardware boot/runtime behavior on the affected SoCs or boards.
