# Research: sources/linux/arch/x86/mm/dump_pagetables.c

## Purpose
Implements the core x86 page-table walker and formatter used to dump mappings, annotate major virtual-address regions, and optionally detect writable-and-executable mappings.

## Important APIs/Data Structures
- Central state is `struct pg_state`, which wraps `struct ptdump_state` plus formatting, marker, and W+X accounting data.
- Address segmentation is described by `struct addr_marker` and the architecture-specific `address_markers[]` tables.
- Exports `ptdump_walk_pgd_level_core()`, `ptdump_walk_pgd_level()`, `ptdump_walk_pgd_level_debugfs()`, `ptdump_walk_user_pgd_level_checkwx()`, and `ptdump_walk_pgd_level_checkwx()`.

## Control Flow
- Initializes address markers at boot in `pt_dump_init()` because several boundaries are runtime values.
- During a walk, the `effective_prot_*()` callbacks accumulate effective permissions from upper levels downward.
- `note_page()` coalesces contiguous entries that share effective and raw protections, flushing output only when permissions, level, or address-region marker changes.
- Optional W+X checking counts pages that are both writable and executable and emits a final pass/fail log message.

## Dependencies
- Includes debugfs, KASAN, MM, scheduler, seq_file, PCI, and `linux/ptdump.h`.
- Depends on architecture paging macros, `ptdump_walk_pgd()`, `kernel_to_user_pgdp()`, `__supported_pte_mask`, and many x86 virtual-address layout constants.

## Integration Points
- Provides the backend used by `debug_pagetables.c`.
- Serves both interactive debugfs dumps and boot/runtime W+X audits of kernel and PTI user page tables.
- Integrates address-space knowledge from CPU entry area, fixmap, vmalloc, KASAN, EFI, modules, and other x86 virtual regions.

## Risks
- Output correctness depends on correctly combining upper-level and leaf permissions; mistakes can hide real W+X mappings or misreport protections.
- The address-marker tables are architecture- and config-sensitive, so stale boundaries can make dumps misleading.
- Although debug-oriented, the W+X checker emits security-significant results.

## Test/Build Signals
- No direct tests in the file.
- Build is gated by `CONFIG_PTDUMP`; runtime signals are debugfs dumps and log output from the W+X checking entry points.
