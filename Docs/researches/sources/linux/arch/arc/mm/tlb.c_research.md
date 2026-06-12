# Research: sources/linux/arch/arc/mm/tlb.c

## Purpose
Implements ARC MMU/TLB management: entry insertion/erasure, local and SMP shootdowns, software preinstallation of translations, MMU capability decoding, and duplicate-entry recovery.

## Important APIs/Data Structures
- `mmuinfo` caches MMU version, page size, superpage size, PAE, and TLB geometry.
- Per-CPU `asid_cache` tracks the software view of the active ASID.
- Key APIs include `local_flush_tlb_*`, `flush_tlb_*`, `update_mmu_cache_range()`, `update_mmu_cache_pmd()`, `arc_mmu_mumbojumbo()`, `arc_mmu_init()`, and `do_tlb_overlap_fault()`.

## Control Flow
- Version-specific helpers choose the right programmer's model for TLB probe, insert, and delete.
- Flush routines either iterate explicit entries or switch ASIDs heuristically for large user ranges.
- `create_tlb()` converts a Linux PTE into ARC PD0/PD1 descriptors and inserts it when fault handling wants an eager TLB fill.
- `update_mmu_cache_range()` couples TLB creation with delayed D-cache/I-cache maintenance for executable pages.
- Init code decodes the MMU BCR, validates kernel-versus-hardware compatibility, enables the MMU, and seeds scratch PGD state.

## Dependencies
- Depends on ARC aux registers, ASID helpers, page-table bit definitions, transparent hugepage config, SMP IPIs, and cache helpers from `cache.c`.
- Cooperates with `tlbex.S` fast-path miss refill and `fault.c` slow-path fault handling.

## Integration Points
- Generic MM shootdown hooks call into the exported flush routines.
- Page-fault completion uses `update_mmu_cache_range()` and THP uses `update_mmu_cache_pmd()`.
- Duplicate-PD faults from hardware land in `do_tlb_overlap_fault()`.

## Risks
- ASID correctness is central; races between checking ASID allocation and erasing entries are explicitly guarded with local IRQ disable.
- PTE-to-TLB permission translation mirrors Linux's compact permission bits into separate K/U hardware bits and must stay exact.
- The overlap-fault recovery path is defensive hardware-workaround logic and indicates either silicon quirks or deeper kernel issues.

## Test/Build Signals
- Runtime signals include correct fault refill behavior, working SMP shootdowns, executable-page cache/TLB coherence, and stable THP handling when enabled.
- Boot-time `arc_mmu_mumbojumbo()` output and panic checks validate MMU version/page-size compatibility.
