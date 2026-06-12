# Research: sources/linux/arch/s390/mm/dump_pagetables.c

## Purpose
Implements the s390 kernel page-table dump and W+X audit logic. It walks `init_mm` page tables, formats contiguous ranges by protection/level, labels notable virtual regions, and optionally exposes the result via `debugfs`.

## Important APIs/Data Structures
- `struct addr_marker`: start/end markers for named address-space regions such as kernel image, lowcore, modules, `vmemmap`, and `vmalloc`.
- `struct pg_state`: walk-time state carrying the generic `ptdump_state`, current protection/level, marker cursor, and W+X accounting.
- `ptdump_walk_pgd()`: generic walker invoked with s390-specific callbacks `note_page_pte/pmd/pud/p4d/pgd`.
- `ptdump_check_wx()`: boot/runtime audit entry point that scans kernel mappings and logs whether unexpected writable+executable pages exist.
- `pt_dump_init()`: computes `max_addr`, builds/sorts markers, and conditionally registers `kernel_page_tables` in `debugfs`.

## Control Flow
`pt_dump_init()` runs as a `device_initcall`, derives the maximum address reachable by the current kernel ASCE, then registers markers for major regions. During a dump or W+X check, the walker calls `note_page*()` per level. `note_page()` coalesces adjacent entries with identical effective protection and level, emits completed ranges, advances markers, and delegates W+X tracking to `note_prot_wx()`. `note_page_flush()` forces the final range to print at the end of the walk.

## Dependencies
- Generic MM/debug interfaces: `linux/ptdump.h`, `seq_file`, `debugfs`, `sort`, `kvrealloc`.
- s390 memory layout symbols and helpers: lowcore, amode31 ranges, `vmemmap_size`, `ident_map_size`, `nospec_uses_trampoline()`, `cpu_has_bear()`, `cpu_has_nx()`.
- `cpa_mutex` from page-attribute code protects debug dumps against concurrent kernel mapping changes.

## Integration Points
- Boot-time security signal via `ptdump_check_wx()`.
- Human inspection through `debugfs` when `CONFIG_PTDUMP_DEBUGFS` is enabled.
- Shares region naming with other s390 VM layout code through linker/arch symbols.

## Risks
- `max_addr` is inferred from the active kernel ASCE type; if that encoding assumption changes, the walker could under- or over-scan.
- W+X exceptions are architecture-specific; the lowcore/trampoline special case is easy to regress when mitigation behavior changes.
- Marker correctness depends on keeping region boundaries synchronized with the rest of the architecture memory layout.

## Test/Build Signals
- Gated by `CONFIG_PTDUMP_DEBUGFS`, `CONFIG_KFENCE`, `CONFIG_KMSAN`, and `CONFIG_KASAN`.
- Emits `pr_info`/`pr_warn` status for the W+X audit, which is a practical boot validation signal.
- Uses `WARN_ONCE(IS_ENABLED(CONFIG_DEBUG_WX), ...)` to turn unexpected W+X mappings into stronger diagnostics.
