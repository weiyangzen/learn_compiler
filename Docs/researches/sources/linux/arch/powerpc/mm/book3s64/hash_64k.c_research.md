# Research: sources/linux/arch/powerpc/mm/book3s64/hash_64k.c

## Purpose
Implements the hash-MMU page fault insertion path for standard mappings on 64K-page kernels. The file handles both true 64K HPTE insertion and the fallback case where a 64K Linux PTE must be represented as sixteen 4K hash entries.

## Important APIs/Data Structures
- `__hash_page_4K()`: hashes one 4K subpage from a 64K Linux PTE, including subpage-protection filtering, combo-mode bookkeeping, and HPTE slot retry logic.
- `__hash_page_64K()`: hashes a full 64K mapping when the processor and mapping attributes allow it.
- `__rpte_sub_valid()` and `hpte_soft_invalid()`: interpret packed `real_pte_t` hash-slot metadata and reserve a software-only invalid-slot encoding.
- `real_pte_t`, `mmu_psize_defs[]`, `htab_hash_mask`, and `mmu_hash_ops`: the core state this file reads to translate Linux PTE state into hash-table operations.

## Control Flow
Fault handling arrives here from `hash_page_mm()` in `hash_utils.c`. Both fast paths first atomically mark the Linux PTE busy, validate access permissions, and set accessed or dirty state. `__hash_page_4K()` then derives a subpage index, decides whether an older 64K hash entry must be invalidated, tries `hpte_updatepp()` for an existing subpage slot, and falls back to repeated primary or secondary insertion if no reusable HPTE exists. `__hash_page_64K()` follows the same broad pattern but treats the mapping as a single HPTE and can bail out if cache-inhibited mappings are not legal at 64K. Both functions restore the busy bit, update stored slot metadata, and optionally trigger `hpt_do_stress()` for stress mode.

## Dependencies
- Relies on `hash_utils.c` for `htab_convert_pte_flags()`, `hash_page_do_lazy_icache()`, `pte_get_hash_gslot()`, `flush_hash_page()`, and `hpt_do_stress()`.
- Uses the backend operation table populated by `hash_native.c` or another hash backend through `mmu_hash_ops`.
- Consumes static-branch helpers from `internal.h` to decide whether HPT stress mode is active.

## Integration Points
- Called only as part of the main hash fault path in `hash_utils.c`.
- Shares HPTE slot encoding rules with `hash_tlb.c`, which later flushes entries using the same stored `real_pte_t` metadata.
- Interacts with hugepage code indirectly because combo-mode transitions must invalidate conflicting 64K entries before 4K subpage hashing begins.

## Risks
- The busy-bit protocol is concurrency-sensitive; a missed unlock or stale slot encoding would corrupt later fault or flush handling.
- The reserved soft-invalid slot encoding means hardware-valid slots can be unusable to software, so retry and eviction behavior matters for forward progress.
- The 64K-to-4K demotion path depends on the rest of the subsystem interpreting `H_PAGE_COMBO`, `H_PAGE_4K_PFN`, and hash-slot fragments consistently.

## Test/Build Signals
- Controlled by `CONFIG_PPC_64K_PAGES`; without that configuration this file is effectively irrelevant.
- Failure signals appear as `hash_failure_debug()` reports from callers when insertion returns `-1`.
- Runtime stress hooks through `stress_hpt()` provide an internal signal path for exercising collision and eviction behavior.
