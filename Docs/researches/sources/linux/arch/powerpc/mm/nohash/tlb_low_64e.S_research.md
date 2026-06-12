# Research: sources/linux/arch/powerpc/mm/nohash/tlb_low_64e.S

## Purpose
- Implements Book3E-64 TLB miss handlers in assembly, covering both bolted linear-map software walks and e6500 hardware-tablewalk/indirect-entry paths.
- Also supplies second-level miss handlers for virtual page tables and for the bolted linear mapping used during Book3E nohash operation.

## Important APIs/Data Structures
- Defines exception entry points such as `data_tlb_miss_bolted`, `instruction_tlb_miss_bolted`, `data_tlb_miss_e6500`, `instruction_tlb_miss_e6500`, `virt_page_table_tlb_miss`, and `tlb_load_linear`.
- Uses shared prolog/epilog macros to save PACA-backed exception frames and to re-enter generic storage-fault handlers on unrecoverable misses.

## Control Flow
- The bolted handler classifies user versus kernel faults, walks PGD/PUD/PMD/PTE levels directly out of the current or kernel page-table roots, checks permissions, and synthesizes MAS2/MAS3/MAS7 before issuing `tlbwe`.
- The e6500 path acquires a per-core reservation for indirect-entry management, invalidates a reused indirect slot when SMT errata demand it, walks the Linux page tables, and installs either a 2M indirect mapping or a huge direct mapping using software round-robin ESEL selection.
- Secondary handlers recover translations for virtual page-table accesses and the linear map; on fault they unwind back into `exc_data_storage_book3e` or `exc_instruction_storage_book3e` using saved outer-frame context.

## Dependencies
- Closely coupled to PACA layout, exception-frame offsets, MAS register semantics, and Book3E feature fixup macros.
- Consumes globals initialized by `tlb_64e.c`, especially `linear_map_top`, default MAS4 programming, and patched exception vector targets.

## Integration Points
- These labels are the runtime targets installed by `patch_exception()` in `tlb_64e.c` when hardware tablewalk is enabled.
- The handlers assume Linux page-table formats established by `pgtable.c`/`pgtable_64.c` and permission bits shared with the rest of the PowerPC MM layer.

## Risks
- This is one of the most fragile paths in the subset: a bad permission test, broken MAS field composition, or incorrect PACA save/restore sequence turns ordinary TLB misses into recursive faults or silent corruption.
- The SMT/e6500 indirect-entry lock and erratum workaround are subtle; races here could invalidate the wrong entry or expose another thread to partially rewritten TLB state.
- Several comments call out historical complexity and optimization debt, especially in second-level miss handling where restart-at-level-0 is used to simplify clobber management.

## Test/Build Signals
- There is no direct logging; the primary signals are successful early boot and absence of TLB-miss loops on Book3E-64 systems.
- Compile-time paths depend on KVM HV support, SMT feature bits, and Book3E CPU feature fixups.
- Because this file backs live exception vectors, even simple smoke tests like booting to userspace and exercising vmalloc/linear-map accesses are meaningful validation signals.
