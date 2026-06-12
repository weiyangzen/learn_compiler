# Research: sources/linux/arch/arm/mm/proc-xsc3.S

## Purpose
This file implements low-level MMU, cache, DMA, suspend, and page-table operations for Intel/Marvell XScale3 (XSC3) ARM cores. It is the architecture-specific backend behind `struct processor` and cache/TLB maintenance for that CPU family.

## Important APIs/Data Structures
- Exported processor hooks include `cpu_xsc3_proc_init`, `cpu_xsc3_proc_fin`, `cpu_xsc3_reset`, `cpu_xsc3_do_idle`, `cpu_xsc3_switch_mm`, `cpu_xsc3_set_pte_ext`, `cpu_xsc3_dcache_clean_area`, DMA map/unmap helpers, cache flush helpers, and suspend/resume hooks.
- Internal helper macros `cpwait_ret` and `clean_d_cache` encode XSC3-specific CP15 synchronization and full-cache cleaning.
- `cpu_xsc3_mt_table` maps Linux memory types to hardware PTE C/B/TEX encodings, including coherent/shared handling.
- `xsc3_crval` contains the clear/set masks used by `__xsc3_setup` when synthesizing SCTLR state.
- The `xsc3_proc_info` macro emits `.proc.info.init` records for matching MIDR values.

## Control Flow
- Runtime cache helpers select between whole-cache and line-by-line maintenance based on region size or DMA direction, then emit the appropriate CP15 maintenance operations plus write/prefetch barriers.
- `cpu_xsc3_switch_mm` cleans D-cache state, invalidates instruction side state, forces TTBR caching in L2, writes the translation-table base, and invalidates TLBs.
- `cpu_xsc3_set_pte_ext` runs the shared XScale PTE prologue/epilogue, looks up the memory-type bits in `cpu_xsc3_mt_table`, and adds `PTE_EXT_COHERENT` for shared mappings.
- `__xsc3_setup` performs early boot invalidations, installs TTBR state, enables CP6 access, configures auxiliary control bits including L2 support, then returns an initialized control-register value.
- The bottom of the file emits `proc_info` entries for Intel and Marvell XSC3-like MIDRs.

## Dependencies
- Depends on ARM MM headers, `proc-macros.S`, and shared XScale page-table macros like `xscale_set_pte_ext_prologue`.
- Controlled by `CONFIG_ARM_CPU_SUSPEND` and `CONFIG_CACHE_XSC3L2` for L2 enablement.
- Uses `v4wbi_tlb_fns`, `xsc3_mc_user_fns`, and `xsc3_cache_fns` tables defined elsewhere in arch/arm/mm.

## Integration Points
- C-visible references are declared in [`sources/linux/arch/arm/mm/proc.c`](/home/sansha-2/Github/learn_compiler/sources/linux/arch/arm/mm/proc.c).
- The generated `proc_info` objects integrate with ARM CPU detection and processor-function selection.
- Cache/DMA behavior affects higher-level DMA APIs and executable mapping coherency across the architecture code.

## Risks
- XSC3 logic depends on exact CP15 opcodes, barrier sequencing, and L2/TTBR attribute bits; mistakes can create coherency or boot issues rather than clean failures.
- Shared code reuse with XScale (`xscale_set_pte_ext_*`) means assumptions can leak between related but different cores.
- DMA and cache-maintenance functions are easy to regress because alignment and writeback semantics differ by operation type.

## Test/Build Signals
- Successful ARM assembly and correct linking of `xsc3_processor_functions`/`proc_info` entries are the immediate build signals.
- Runtime validation is successful boot, correct executable mapping coherence, DMA correctness, and suspend/resume behavior on XSC3-derived systems.
- There are no unit tests; regressions appear as cache corruption, stale instruction execution, or MMU faults.

