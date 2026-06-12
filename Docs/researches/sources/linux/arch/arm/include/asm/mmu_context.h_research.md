# Research: sources/linux/arch/arm/include/asm/mmu_context.h

## Purpose
Defines the ARM MMU-context switching contract, including vmalloc synchronization and ASID-sensitive context management hooks.

## Important APIs/Data Structures
- Functions and inline entry points exposed here include `__check_vmalloc_seq`, `check_vmalloc_seq`, `init_new_context`, `a15_erratum_get_cpumask`.
- There are no major C structure definitions in this header; the main API surface is encoded in constants and macros.
- Notable macros or constants include `__ASM_ARM_MMU_CONTEXT_H`, `init_new_context`, `finish_arch_post_lock_switch`, `activate_mm`, `enter_lazy_tlb`.

## Control Flow
- Compile-time control flow is heavily shaped by `CONFIG_MMU`, `CONFIG_ARM_LPAE`, `CONFIG_CPU_HAS_ASID`, `CONFIG_ARM_ERRATA_798181`, `CONFIG_VMAP_STACK`, which means different ARM build profiles see different declarations, stubs, or inline paths.
- Runtime behavior is thin in the header itself: helpers such as `__check_vmalloc_seq`, `check_vmalloc_seq`, `init_new_context`, `a15_erratum_get_cpumask` mostly compute simple values inline or forward work to out-of-line implementations.

## Dependencies
- Direct includes are `linux/compiler.h`, `linux/sched.h`, `linux/mm_types.h`, `linux/preempt.h`, `asm/cacheflush.h`, `asm/cachetype.h`, `asm/proc-fns.h`, `asm/smp_plat.h`, and 2 more.
- Build-time dependencies are dominated by ARM feature flags such as `CONFIG_MMU`, `CONFIG_ARM_LPAE`, `CONFIG_CPU_HAS_ASID`, `CONFIG_ARM_ERRATA_798181`, `CONFIG_VMAP_STACK`.

## Integration Points
- Integration sits in the ARM memory-management pipeline, from early page-table construction through runtime mapping, fault, and cache-maintenance paths.
- Key integration hooks visible in this file are `__check_vmalloc_seq`, `check_vmalloc_seq`, `init_new_context`, `a15_erratum_get_cpumask`; matching implementations or consumers elsewhere in the ARM tree are required for the contract to matter at runtime.

## Risks
- Multiple `CONFIG_*` forks increase the chance of stale stubs, untested branches, or architecture-specific build regressions.

## Test/Build Signals
- Header guard `__ASM_ARM_MMU_CONTEXT_H` is the first inclusion-sanity signal for the file.
- There are no explicit self-test hooks in the header; confidence comes from successful ARM builds that exercise the relevant configuration branches.
- There are 5 distinct `CONFIG_*` references in the file, which makes multi-config build coverage more important than unit-style testing.
