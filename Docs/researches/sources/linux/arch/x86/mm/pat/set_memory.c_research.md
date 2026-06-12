# Research: sources/linux/arch/x86/mm/pat/set_memory.c

## Purpose
This is x86’s change-page-attribute implementation. It updates kernel page-table permissions and cache modes, handles large-page splitting/collapsing, maintains alias consistency between direct-map and high mappings, supports memory-encryption transitions, and exposes the exported `set_memory_*` and `set_pages_*` APIs used across the kernel.

## Important APIs/data structures
- Core work context: `struct cpa_data`.
- Main engines: `change_page_attr_set_clr()`, `__change_page_attr_set_clr()`, `__change_page_attr()`, `cpa_process_alias()`, `cpa_flush()`.
- Lookup helpers: `lookup_address_in_pgd_attr()`, `lookup_address()`, `lookup_pmd_address()`, `slow_virt_to_phys()`.
- Large-page management: `should_split_large_page()`, `split_large_page()`, `collapse_large_pages()`.
- Exported APIs include `set_memory_uc/wc/wt/wb/x/nx/ro/rw/np/p/4k/global/nonglobal`, `set_memory_encrypted/decrypted`, `set_pages_*`, `kernel_map_pages_in_pgd()`, and `kernel_unmap_pages_in_pgd()`.
- Statistics/debug plumbing includes direct-map counters, optional CPA stats debugfs, and the internal inclusion of `cpa-test.c` under `CONFIG_CPA_DEBUG`.

## Control flow
- Public entry points normalize requested protection masks and call `change_page_attr_set_clr()`.
- That function sanitizes alignment, flushes stale kmap/vmalloc aliases, initializes `cpa_data`, and iterates page-by-page or page-array through `__change_page_attr_set_clr()`.
- `__change_page_attr()` looks up the current translation. For 4K entries it edits the leaf PTE directly after static-protection and W^X checks. For large mappings it tries to preserve the large mapping or splits it into lower-level tables first.
- Primary-path updates optionally recurse through `cpa_process_alias()` to update the direct map and, on x86_64, the kernel high mapping that aliases the same PFN.
- After successful mutation, `cpa_flush()` performs targeted or global TLB/cache flushes and may collapse eligible large mappings again.
- Cache-mode APIs coordinate with `memtype.c` before and after page-table updates. Encryption conversion paths use a separate lock and hypervisor callbacks around the CPA mutation.

## Dependencies
- Depends heavily on x86 paging helpers, TLB flush helpers, direct-map state, and PAT memtype reservation functions from `memtype.c`.
- Uses `pgd_lock` for page-table structure consistency and `cpa_lock` to serialize dangerous large-page transitions.
- Optional debug/test features depend on `debugfs`, `procfs`, `CONFIG_X86_CPA_STATISTICS`, `CONFIG_DEBUG_PAGEALLOC`, and `CONFIG_CPA_DEBUG`.

## Integration points
- `pat/Makefile` always builds this file.
- `memtype.c` provides the cache-mode reservation/synchronization layer wrapped by many `set_memory_*` APIs here.
- `pti.c` calls `set_memory_nonglobal()` and `set_memory_global()` while building PTI-safe mappings.
- `cpa-test.c` is compiled into this file directly for internal self-testing.

## Risks
- This file sits on correctness-critical paths: mistakes can create mixed TLB sizes, broken alias permissions, W^X violations, or cache-type conflicts.
- Large-page split/collapse logic is concurrency-sensitive and relies on careful flush ordering to avoid undefined hardware behavior.
- The direct-map/highmap alias updates are architecture-specific and easy to regress when changing mapping topology.
- Encryption conversion has extra hypervisor and crash-path constraints through `mem_enc_lock`.

## Test/build signals
- Optional debugfs files include `cpa_stats`; `/proc/meminfo` reports direct-map page-size counts via `arch_report_meminfo()`.
- `CONFIG_CPA_DEBUG` enables the embedded `cpa-test.c` self-test.
- Many failures surface as `CPA ...` warnings, W^X warnings, or PAT synchronization errors in the kernel log.
