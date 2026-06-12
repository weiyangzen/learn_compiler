# Research: sources/linux/arch/powerpc/include/asm/book3s/64/tlbflush-radix.h

## Purpose
Declares radix-MMU-specific TLB and page-walk-cache invalidation interfaces for PPC64. It also provides helpers to translate architecture page sizes into the hypervisor invalidation encoding.

## Important APIs/Data Structures
Important APIs are `psize_to_rpti_pgsize()`, `mmu_get_ap()`, `radix__tlbiel_all()`, LPID-scoped flush helpers, range/page/mm flush helpers, collapsed-PMD flush helpers, and `radix__flush_tlb_all()`. `RIC_FLUSH_TLB/PWC/ALL` are the core invalidation-scope constants.

## Control Flow
The helper layer converts page-size enums to H_CALL invalidation encodings, then callers choose local vs global, page vs range, or LPID-scoped invalidations. When `CONFIG_PPC_RADIX_MMU` is off, the LPID helpers downgrade to `WARN_ON(1)` stubs to catch invalid linkage.

## Dependencies
Depends on `hvcall.h`, `mmu_psize_defs`, and out-of-line radix TLB flush implementations. SMP configuration changes whether some higher-level wrappers expand to local or external declarations.

## Integration Points
Used by the higher-level `book3s/64/tlbflush.h` wrapper and by radix page-table/hugetlb code that needs precise flushes. It also interfaces with guest/LPID invalidation flows.

## Risks
Mode or scope mistakes can leave stale radix TLB or page-walk-cache state. The stubbed non-radix `WARN_ON` behavior is helpful for catching integration errors but will still represent a hard functional failure if reached.

## Test/Build Signals
Build signal is successful linkage of radix flush symbols when radix MMU support is enabled. Runtime signals are correct permission and unmap behavior, plus guest LPID invalidation working on radix-capable systems.
