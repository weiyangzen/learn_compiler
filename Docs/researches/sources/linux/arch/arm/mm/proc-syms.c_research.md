# Research: sources/linux/arch/arm/mm/proc-syms.c

## Purpose
Exports the low-level ARM processor, cache, user-page, and TLB helper symbols that modules or special in-kernel loaders may need, with the exact symbol surface depending on multi-CPU and multi-implementation build modes.

## Important APIs/Data Structures
- Conditional exports of `cpu_dcache_clean_area`, `cpu_set_pte_ext`, and `processor`.
- Conditional exports of cache helpers like `__cpuc_flush_kern_all`, `__cpuc_flush_user_all`, `__cpuc_coherent_kern_range`, and `cpu_cache`.
- Conditional exports of user-page helpers `__cpu_clear_user_highpage`, `__cpu_copy_user_highpage`, or `cpu_user`.
- Optional export of `cpu_tlb`.

## Control Flow
- There is no runtime control flow beyond module symbol publication.
- Preprocessor branches decide whether to export a concrete single implementation or a dispatch table pointer, depending on `MULTI_CPU`, `MULTI_CACHE`, `MULTI_USER`, and `MULTI_TLB`.

## Dependencies
- ARM cacheflush, TLB, proc-fns, and page headers.
- Kernel module export infrastructure.

## Integration Points
- Connects the per-CPU assembly support in this directory to loadable code that cannot link directly against static arch internals.
- The comment explicitly calls out `loadkernel` support as the reason `cpu_tlb` may be exported.

## Risks
- Exporting the wrong abstraction level for a multi-implementation build would let modules call non-selected low-level routines directly.
- The symbol surface is configuration-sensitive, so out-of-tree consumers can easily make bad assumptions.

## Test/Build Signals
- Entirely compile-time/configuration-driven; no runtime logic exists here.
- Build success and module linkability are the main signals.
