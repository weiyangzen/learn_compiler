# Research: sources/linux/arch/mips/mm/tlbex.c

## Purpose
Synthesizes MIPS TLB refill and fast fault handlers at runtime. It generates R3000- and R4000-style refill, load, store, and modify handlers tailored to the active CPU’s hazards, paging mode, hugepage support, XPA, and hardware table-walker capabilities.

## Important APIs/data structures
- Top-level entry: `build_tlb_refill_handler()`.
- Core code generators include `build_r3000_tlb_refill_handler()`, `build_r4000_tlb_refill_handler()`, `build_r4000_tlb_{load,store,modify}_handler()`, and `build_setup_pgd()`.
- Utility state includes `tlb_handler`, `final_handler`, `labels`, `relocs`, `handler_reg_save[]`, `scratch_reg`, `pgd_reg`, and `hazard_instance`.
- Helper families cover register allocation, PTE conversion, hugepage handling, TLB write hazards, XPA setup, HTW setup, and label/relocation emission through the uasm interface.

## Control flow
`build_tlb_refill_handler()` runs once per system for the shared fastpaths and per CPU for refill-sensitive state. It checks CPU feature constraints, derives paging bit behavior, allocates scratch resources, then selects either R3000 or R4000 generation. The generators emit uasm instructions into temporary buffers, resolve labels/relocations, copy the final code into the reserved assembly ranges from `tlb-funcs.S`, flush instruction caches, and optionally enable XPA and HTW after the handler code is in place.

## Dependencies
This file depends heavily on `asm/uasm.h`, CPU feature detection, cacheflush helpers, MMU context and page-table definitions, and the exported placeholder symbols from `tlb-funcs.S` plus slowpath handlers in `tlbex-fault.S`.

## Integration points
It is called from `tlb_init()` in both `tlb-r3k.c` and `tlb-r4k.c`. The generated code reads live page tables, writes CP0 TLB state, and jumps to `tlb_do_page_fault_{0,1}` when the fastpath cannot complete. It also configures processor features such as XPA and the hardware page-table walker.

## Risks
This is one of the highest-risk files in the set because it encodes CPU errata, pipeline hazards, scratch-register policy, hugepage special cases, and dynamic code generation. A small mistake can create non-deterministic faults that only appear on particular cores or feature combinations.

## Test/build signals
Build-time feature gates include `CONFIG_64BIT`, `CONFIG_XPA`, `CONFIG_MIPS_HUGE_TLB_SUPPORT`, `CONFIG_CPU_MICROMIPS`, and many CPU workaround flags. Runtime signals include debug dumps of generated handlers, panic-on-overflow guards, and messages when HTW or XPA are enabled.
