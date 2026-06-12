# Research: sources/linux/arch/arm/mm/flush.c

## Purpose
- Implements higher-level ARM cache flush and user-page coherency helpers above the raw cache backend, covering MM/VMA/page flushes, ptrace/uprobes, and dcache alias management.

## Important APIs/Data Structures
- Public cache hooks `flush_cache_mm`, `flush_cache_range`, `flush_cache_pages`, `copy_to_user_page`, `flush_uprobe_xol_access`, `flush_dcache_folio`, `flush_dcache_page`, and `__flush_anon_page`.
- Alias helpers `flush_pfn_alias`, `flush_icache_alias`, `__flush_ptrace_access`, `__flush_dcache_folio`, and `__sync_icache_dcache`.
- Optional heavy barrier interface `arm_heavy_mb` / `soc_mb` under `CONFIG_ARM_HEAVY_MB`.

## Control Flow
- The file branches early on cache topology: VIVT paths delegate to `vivt_*` helpers, while VIPT aliasing paths create temporary alias mappings at `FLUSH_ALIAS_START` and perform broadcast or icache flushes as needed.
- `copy_to_user_page` copies bytes into a page mapped in another process and then routes through `flush_ptrace_access` so executable mappings and aliasing caches become coherent before userspace runs the modified page.
- Folio/page dcache flushing first cleans the kernel mapping, then handles user alias concerns differently for highmem, nonaliasing VIPT, and aliasing page-cache mappings.
- When enabled, `arm_heavy_mb` composes outer-cache sync with an SoC-specific memory barrier callback.

## Dependencies
- Uses cache topology probes from `asm/cachetype.h`, low-level cache ops from `asm/cacheflush.h`, TLB helpers, SMP broadcast helpers, and local `mm.h` alias-slot macros.
- Relies on generic folio, VMA, highmem, and uprobe/page-cache infrastructure.

## Integration Points
- Serves as the generic ARM cache-coherency layer for VM operations, ptrace writes, uprobes, and page-cache transitions.
- Cooperates with `copypage-*` backends, `fault-armv.c`, and executable page setup to keep D-cache/I-cache state aligned.

## Risks
- Cache alias handling is architecture-fragile; a wrong branch on cache topology or missing broadcast can create self-modifying-code failures and stale user data.
- The helper set is widely reused, so small semantic changes can affect ptrace, page faults, filesystems, uprobes, and DMA-adjacent code paths.

## Test/Build Signals
- Build behavior varies with `CONFIG_CPU_CACHE_VIPT`, `CONFIG_ARM_HEAVY_MB`, `CONFIG_OUTER_CACHE_SYNC`, `CONFIG_SMP`, and cache-model options.
- Runtime signals include stale executable code after patching, page-cache alias bugs, or heavy-barrier related ordering failures on specific SoCs.
