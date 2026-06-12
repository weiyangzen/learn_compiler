# Research: sources/linux/arch/arm/mach-davinci/common.h

## Purpose
This header provides machine-local declarations, register constants, and compile-time contracts for neighboring `mach-davinci` sources.

## Important APIs/Data Structures
Named data structures: `davinci_gpio_controller`, `davinci_soc_info`, `map_desc`, `davinci_id`.
Notable constants/macros: `__ARCH_ARM_MACH_DAVINCI_COMMON_H`, `DAVINCI_INTC_START`, `DAVINCI_INTC_IRQ`, `SRAM_SIZE`.

## Control Flow
The main flow gathers suspend context, programs PMU/clock/DDR state, enters a low-power primitive or secure firmware call, and restores boot vectors, cache state, and wake masks on resume.

## Dependencies
Direct code dependencies: `linux/clk.h`, `linux/compiler.h`, `linux/types.h`, `linux/reboot.h`, `asm/irq.h`.
The file also depends on generic ARM machine infrastructure and sibling `mach-davinci` sources that provide the helpers or declarations referenced by its local includes.

## Integration Points
This file integrates mainly by being compiled into the machine family and included or invoked by adjacent support files.

## Risks
- Register offsets and MMIO sequencing must stay aligned with the hardware manual; mistakes usually fail at boot time and are difficult to debug.
- Suspend paths are brittle because resume requires exact save/restore ordering across PMU, cache, firmware, and wake-up state.
- Header drift is risky because register definitions and prototypes are shared contracts; one stale macro can break multiple translation units.
- IRQ numbering and domain mapping bugs can surface as missing interrupts or wake events rather than obvious crashes.

## Test/Build Signals
Build signal: correctness is inferred indirectly from successful compilation of includers and runtime behavior of the constants/prototypes defined here.
No standalone unit tests are defined in this file; the closest signals are architecture build success and hardware boot/runtime behavior on the affected SoCs or boards.
