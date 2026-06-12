# Research: sources/linux/arch/xtensa/mm/tlb.c

**Purpose**
Implements local TLB invalidation and optional TLB sanity checking for Xtensa MMU systems.

**Important APIs/Data Structures**
- Local flush APIs: `local_flush_tlb_all()`, `_mm()`, `_range()`, `_page()`, and `_kernel_range()`.
- `update_mmu_tlb_range()` glue for generic MM code.
- Optional debug helpers `check_tlb_sanity()` and `check_tlb_entry()`.

**Control Flow**
The file can flush all ITLB/DTLB entries by iterating associative ways, or perform ASID-aware selective invalidation for one mm, range, page, or kernel range. For current mms it may simply invalidate the ASID context and reactivate it. Under `CONFIG_DEBUG_TLB_SANITY`, it reads TLB virtual/translation entries back, compares them against page tables, and escalates to WARN/BUG on suspicious or insane state.

**Dependencies**
- Linux MM types and Xtensa MMU/TLB register operations.
- Uses ASID helpers from `asm/mmu_context.h` and optional folio accounting in debug mode.

**Integration Points**
- System-wide wrappers in `kernel/smp.c` fan these local helpers out across CPUs.
- Generic fault/map paths in `mm/cache.c` and VM code call into these functions through architecture hooks.

**Risks**
- Selective invalidation depends on correct ASID tracking; stale ASIDs can leave ghost translations visible.
- Debug sanity checks are powerful but intrusive and assume the current page tables and TLB formats match exactly.

**Test/Build Signals**
- Build signal: additional deep validation code is present only under `CONFIG_DEBUG_TLB_SANITY`.
- Runtime signal: `pr_debug` range traces and explicit WARN/BUG output from sanity checks.
