# Research: sources/linux/arch/sh/include/asm/mmu_context.h

## Purpose
Provides CPU-family MMU context constants or helper glue that complements the arch-level MMU context code.

## Important APIs/Data Structures
- Primary callable routines include `get_mmu_context`, `init_new_context`, `activate_context`, `switch_mm`, `enable_mmu`, `disable_mmu`.
- Important macros and constants include `__ASM_SH_MMU_CONTEXT_H`, `MMU_CONTEXT_ASID_MASK`, `MMU_CONTEXT_VERSION_MASK`, `MMU_CONTEXT_FIRST_VERSION`, `MMU_NO_ASID`, `NO_CONTEXT`, `asid_cache(cpu)`, `cpu_context(cpu, mm)`, ....
- Direct include dependencies visible in the file are `<cpu/mmu_context.h>`, `<asm/tlbflush.h>`, `<linux/uaccess.h>`, `<linux/mm_types.h>`, `<asm/io.h>`, `<asm-generic/mm_hooks.h>`, `<asm/mmu_context_32.h>`, `<asm-generic/mmu_context.h>`, ....

## Control Flow
- The file's executable flow is concentrated in `get_mmu_context`, `init_new_context`, `activate_context`, `switch_mm`, `enable_mmu`, `disable_mmu`, which are the main entry points other SH code reaches.
- The key flow occurs during context allocation and task switches, where the definitions here determine how ASIDs or context IDs are assigned and recycled.

## Dependencies
- Direct include dependencies are `<cpu/mmu_context.h>`, `<asm/tlbflush.h>`, `<linux/uaccess.h>`, `<linux/mm_types.h>`, `<asm/io.h>`, `<asm-generic/mm_hooks.h>`, `<asm/mmu_context_32.h>`, `<asm-generic/mmu_context.h>`, ....
- Compile-time behavior is gated by configuration symbols such as `CONFIG_CPU_HAS_PTEAEX`, `CONFIG_CPU_SH3`, `CONFIG_CPU_SH4`, `CONFIG_MMU`.

## Integration Points
- This header is part of the public SH architecture include surface that generic kernel subsystems reach once the SH port is enabled.
- Scheduler and MM context-switch paths depend on these definitions when rotating address-space identifiers.

## Risks
- MMU context mistakes can leak address-space state across tasks or cause stale TLB entries to survive switches.

## Test/Build Signals
- Build validation includes successful compilation and linkage of entry points such as `get_mmu_context`, `init_new_context`, `activate_context`, `switch_mm`, `enable_mmu`, `disable_mmu`.
- File shape signal: this header is 178 lines long, so unusually large diffs here are likely to affect multiple call sites or compile-time consumers.
