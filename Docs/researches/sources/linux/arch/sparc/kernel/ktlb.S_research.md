# Research: sources/linux/arch/sparc/kernel/ktlb.S

## Purpose
This assembly file implements sparc64 kernel ITLB/DTLB miss handling for kernel mappings. It handles fast-path TSB lookups, kernel page-table walks, special-case address regions such as OBP/vmalloc/vmemmap, and hands unrecoverable cases to the common real-fault path.

## Important APIs and Data Structures
- Entry labels such as `kvmap_itlb`, `kvmap_itlb_4v`, `kvmap_dtlb`, and `kvmap_dtlb_4v`.
- Macro-based helpers from included headers: `KERN_TSB_LOOKUP_TL1`, `KERN_TSB4M_LOOKUP_TL1`, `KERN_PGTABLE_WALK`, `TSB_LOCK_TAG`, `TSB_WRITE`, and `OBP_TRANS_LOOKUP`.
- Patchable `.sun4v_2insn_patch` sections used to rewrite native TLB-load sequences for hypervisor-based systems.

## Control Flow
On instruction misses, the code reads the MMU tag, rejects near-null kernel addresses, tries a TSB lookup, and falls back to either OBP translation or a kernel page-table walk. Successful translation writes a TSB entry and reloads the ITLB, or branches to `sun4v_itlb_load` on patched sun4v systems.

The DTLB path first distinguishes linear from non-linear mappings. Linear mappings can use a 4MB TSB fast path unless `CONFIG_DEBUG_PAGEALLOC` forces base-page lookups. Non-linear addresses check for null dereferences, optional `VMEMMAP_BASE`, vmalloc/modules windows, and OBP ranges before falling back to page-table walking. Long-path handlers switch privileged state and branch into `sparc64_realfault_common` or `winfix_trampoline`.

## Dependencies
- MMU/TSB macro definitions from `<linux/pgtable.h>`, `<asm/head.h>`, `<asm/asi.h>`, `<asm/page.h>`, and `<asm/tsb.h>`.
- Symbols such as `LOW_OBP_ADDRESS`, `VMALLOC_END`, `VMEMMAP_BASE`, `sun4v_*_load`, and `sparc64_realfault_common`.
- Build-time config branches for `CONFIG_DEBUG_PAGEALLOC` and `CONFIG_SPARSEMEM_VMEMMAP`.

## Integration Points
- Closely coupled to the trap table and low-level MMU miss vectors.
- Shares the `.sun4v_2insn_patch` mechanism with `module.c`, which patches loaded modules for sun4v.
- Feeds common fault handling through `sparc64_realfault_common` and window-fixup code.

## Risks
- This is privileged trap-level assembly; any wrong register convention or patched instruction sequence can deadlock or crash the kernel immediately.
- Address-range branching is architecture-specific and sensitive to constants like `MODULES_VADDR` and `LOW_OBP_ADDRESS`.
- sun4u vs sun4v behavior depends on patch sections being applied correctly.

## Test/Build Signals
- Build is architecture- and config-specific, with conditional sections for sparsemem and debug page allocation.
- The explicit `.sun4v_2insn_patch` sections are a strong integration signal: `module_finalize()` in `module.c` patches these sequences for hypervisor systems.
- No standalone tests appear here; correctness is primarily validated by successful boot and fault handling.
