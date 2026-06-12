# Research: sources/linux/arch/arm/mach-versatile/spc.h

## Purpose
- Declares the SPC API exported to the Versatile Express power-management code.
- It is declarative rather than imperative: the file defines interfaces and constants that sibling implementation files rely on.

## Important APIs/Data Structures
- Key C-visible routines are `ve_spc_global_wakeup_irq, ve_spc_cpu_wakeup_irq, ve_spc_set_resume_addr, ve_spc_powerdown, ve_spc_cpu_in_wfi`.
- Important constants/macros include `__SPC_H_`.

## Control Flow
- Headers do not execute directly; their control effect is through preprocessor guards and through the declarations they make available to including translation units.
- Consumers typically include this header before calling `ve_spc_global_wakeup_irq, ve_spc_cpu_wakeup_irq, ve_spc_set_resume_addr, ve_spc_powerdown, ve_spc_cpu_in_wfi` or using `__SPC_H_`.

## Dependencies
- No direct evidence was extracted from the file for this section.

## Integration Points
- Within the scoped file set, sibling users include `sources/linux/arch/arm/mach-versatile/spc.c, sources/linux/arch/arm/mach-versatile/tc2_pm.c`, which means this header is part of the shared contract inside this machine directory.
- It integrates by exporting `ve_spc_global_wakeup_irq, ve_spc_cpu_wakeup_irq, ve_spc_set_resume_addr, ve_spc_powerdown, ve_spc_cpu_in_wfi` to the sibling C or assembly files.

## Risks
- These declarations are a shared ABI inside the directory, so changing a macro layout or prototype signature can desynchronize multiple C and assembly files at once.

## Test/Build Signals
- The file does not embed a dedicated test harness; validation comes from successful compilation, boot on matching hardware, and whether its registered callbacks are exercised.
