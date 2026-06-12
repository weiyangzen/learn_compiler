# Research: sources/linux/arch/arm/mach-at91/pm_suspend.S

## Purpose
- Implements low-level ARM assembly helpers where calling convention, exception fixup behavior, or instruction selection matter more than a C implementation.

## Important APIs/Data Structures
- Important entry points or macro-generated symbols include at91_pm_suspend_in_sram, at91_pm_suspend_in_sram_sz.
- Instruction sequences vary with configuration guards such as CONFIG_CPU_V7, CONFIG_SOC_SAMA7, CONFIG_HAVE_AT91_SAM9X60_PLL, CONFIG_SOC_SAM_V4_V5.

## Control Flow
- Execution enters an SRAM-resident suspend stub that saves state, switches clocks or controller modes, and branches back through a tightly coupled resume path.

## Dependencies
- Assembly depends on helper macros and ABI declarations from linux/linkage.h, linux/clk/at91_pmc.h, pm.h, pm_data-offsets.h.

## Integration Points
- Linked into the ARM architecture support libraries and often exported later through `arch/arm/kernel/armksyms.c` for in-kernel consumers and modules.

## Risks
- Suspend stubs run with minimal services available, so stale offsets or controller assumptions can leave the system unable to resume.

## Test/Build Signals
- Build visibility comes from the public `ENTRY()` symbols at91_pm_suspend_in_sram, at91_pm_suspend_in_sram_sz.
- Conditional assembly keyed by CONFIG_CPU_V7, CONFIG_SOC_SAMA7, CONFIG_HAVE_AT91_SAM9X60_PLL, CONFIG_SOC_SAM_V4_V5 shows which CPU features or mitigations this helper must support.
