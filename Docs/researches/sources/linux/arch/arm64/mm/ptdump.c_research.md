# Research: sources/linux/arch/arm64/mm/ptdump.c

## Purpose
This file implements ARM64 kernel page-table dumping and W+X/UXN validation. It converts live page tables into readable ranges with decoded protection bits, exposes a walk helper consumed by debugfs, and provides a runtime self-check for insecure executable mappings.

## Important APIs/Data Structures
- `pte_bits[]` describes how raw PTE/PMD/PUD flags are rendered.
- `kernel_pg_levels[]` maps level names and flag decoders to each page-table level.
- `struct ptdump_pg_state` is filled and advanced by `note_page()`.
- Public functions: `ptdump_walk()`, `ptdump_check_wx()`, and the per-level callbacks `note_page_pte/pmd/pud/p4d/pgd()`.
- `kernel_ptdump_info` stores the default walk target for `init_mm`.

## Control Flow
- `ptdump_initialize()` computes per-level masks from the `pte_bits` table.
- `ptdump_walk()` constructs a `ptdump_pg_state`, sets the target range, and delegates the actual traversal to `ptdump_walk_pgd()`.
- During traversal, `note_page()` coalesces consecutive ranges with identical protection and level, prints them when boundaries change, and optionally accounts for non-UXN or W+X pages.
- `ptdump_check_wx()` performs a silent walk over the kernel mapping range and reports success or failure based on accumulated insecure-page counters.
- `ptdump_init()` builds architecture-specific address markers and registers the debugfs file through `ptdump_debugfs_register()`.

## Dependencies
- Generic ptdump infrastructure, debugfs, seq_file, and init MM state.
- ARM64 address-space constants from fixmap, KASAN, memory, and page-table hardware headers.
- Synchronization with `mmu.c` through the static key `arm64_ptdump_lock_key`.

## Integration Points
- The human-readable dump is exposed through debugfs by `ptdump_debugfs.c`.
- `ptdump_check_wx()` is an architecture hardening check that can be called from wider security validation flows.
- The static key around page-table walking coordinates with page-table freeing paths in `mmu.c` to reduce use-after-free risk.

## Risks
- Protection decoding must stay aligned with evolving ARM64 PTE meanings, especially for tagged memory, BTI, and dynamic level folding.
- The check-wx path depends on coalesced ranges and current-protection tracking; mistakes could undercount insecure mappings.
- Marker ranges are architecture-layout-sensitive and can become stale when virtual layout constants move.

## Test/Build Signals
- `device_initcall(ptdump_init)` is the boot registration point.
- Runtime `pr_warn`/`pr_info` output from `ptdump_check_wx()` is a direct safety signal.
- `WARN_ONCE` diagnostics flag the first discovered W+X or non-UXN mapping during checks.
