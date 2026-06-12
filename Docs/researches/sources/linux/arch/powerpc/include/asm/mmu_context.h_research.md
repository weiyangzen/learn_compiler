# Research: sources/linux/arch/powerpc/include/asm/mmu_context.h

## Purpose
Declares the PowerPC MM context-management interface, including context allocation/destruction, SLB or radix context switching, SPAPR TCE IOMMU mm tracking, copro/VAS window accounting, and a few pkey-related helpers.

## Important APIs/Data Structures
Important APIs include `init_new_context()`, `destroy_context()`, `switch_mmu_context()`, `switch_mm_irqs_off()`, `activate_mm()`, `arch_exit_mmap()`, `mm_iommu_*` helpers, `alloc_extended_context()`, `need_extra_context()`, `mm_context_add/remove_copro()`, `mm_context_add/remove_vas_window()`, and `do_h_rpt_invalidate_prt()`.

## Control Flow
Runtime flow depends heavily on platform/MMU mode. Context creation allocates IDs, switch paths choose radix or SLB logic, SPAPR IOMMU helpers register and translate per-mm mappings, and copro/VAS accounting influences whether TLB invalidations must be global. Many helpers compile to stubs outside the relevant configurations.

## Dependencies
Dependencies include generic MM and scheduler state, MMU feature helpers, cputhreads, SPAPR TCE IOMMU support, radix flush machinery, PACA state, and optional pkey support.

## Integration Points
Integration points include scheduler MM switching, KVM radix invalidation support, user-space IOMMU window management, VAS/COPY-PASTE support, and page-key permission logic.

## Risks
Risk is substantial because this code coordinates context-switch correctness and invalidation scope. The copro/VAS counters are especially delicate: the comments explicitly describe why the ordering around `radix__flush_all_mm()` matters, and misuse can leave stale nest-MMU translations behind.

## Test/Build Signals
Build signals should include radix and hash Book3S 64-bit, SPAPR TCE IOMMU, VAS, and non-Book3S builds to verify stub paths. Runtime signals should cover context-switch correctness, IOMMU registration lifecycle, and TLB invalidation behavior when coprocessor or VAS windows are present.
