# Research: sources/linux/arch/powerpc/include/asm/book3s/64/hugetlb.h

## Purpose
Defines PPC64 Book3S hugepage helpers shared across hash and radix translation modes, while explicitly encoding where their semantics diverge. It covers hugepage size selection, flush hooks, and gigantic-page support policy.

## Important APIs/Data Structures
Important APIs are `radix__flush_hugetlb_page()`, `radix__local_flush_hugetlb_page()`, `radix__huge_ptep_modify_prot_commit()`, `hstate_get_psize()`, `gigantic_page_runtime_supported()`, `huge_ptep_modify_prot_start/commit()`, `flush_hugetlb_page()`, `check_and_get_huge_psize()`, and `arch_has_huge_bootmem_alloc()`.

## Control Flow
Helpers first map `hstate` or page-size shift values to architecture MMU page-size enums, then branch on `radix_enabled()` to choose valid hugepage sizes and flush behavior. Firmware feature checks suppress runtime gigantic-page allocation on hash-translation LPARs and preserve bootmem-only allocation for that case.

## Dependencies
Depends on firmware feature detection, `mmu_psize_defs`, `slice.h` constants, and out-of-line hash/radix hugepage implementations. Behavior varies materially between radix and hash modes.

## Integration Points
Integrated with generic hugetlb code, architecture page-table permission-update sequences, and TLB flushing. It is the architecture-specific policy layer that tells generic hugepage code what PPC64 can actually support at runtime.

## Risks
Mode-specific size validation is easy to get wrong, especially in kernels that support both hash and radix. The firmware-dependent gigantic-page restriction also matters because generic code may otherwise assume runtime allocation is always possible.

## Test/Build Signals
Build signals are successful hugetlb compilation under both hash and radix configs. Runtime signals are correct hugepage allocation, permission updates, and flush behavior for the supported size set on each MMU mode.
