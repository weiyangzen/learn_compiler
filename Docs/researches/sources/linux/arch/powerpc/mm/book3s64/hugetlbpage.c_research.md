# Research: sources/linux/arch/powerpc/mm/book3s64/hugetlbpage.c

## Purpose
Implements hugetlb-specific helpers shared by hash and radix Book3S64 MMU modes, with the hash hugetlb fault path being the largest architecture-specific piece in this file.

## Important APIs/Data Structures
- `__hash_page_huge()`: hashes a hugetlb PTE into the hardware hash table when hash MMU mode is active.
- `huge_ptep_modify_prot_start()` and `huge_ptep_modify_prot_commit()`: architecture-specific protocol for temporarily invalidating a huge PTE while permissions are changed.
- `hpage_shift`: exported default hugepage shift selected at boot.
- `hugetlbpage_init_defaultsize()`: chooses the preferred hugepage size based on supported MMU page sizes.

## Control Flow
For hash MMU hugetlb faults, `__hash_page_huge()` validates and busy-locks the hugetlb PTE, ensures Linux has already handled young or dirty state in 4K-hash builds, computes hash permission flags, and tries to update an existing HPTE before falling back to insertion via `hpte_insert_repeating()`. Protection changes use a two-step protocol: `huge_ptep_modify_prot_start()` clears the hardware-present bit while keeping the entry logically present, and `huge_ptep_modify_prot_commit()` either hands off to radix-specific commit logic or reinstalls the huge PTE with `set_huge_pte_at()`. Boot-time default-size selection simply picks the first supported large size from a fixed preference order.

## Dependencies
- Uses `htab_convert_pte_flags()`, `hash_page_do_lazy_icache()`, and `hpte_insert_repeating()` from `hash_utils.c`.
- Calls `radix__huge_ptep_modify_prot_commit()` from `radix_hugetlbpage.c` when radix is enabled.
- Reads global page-size capabilities from `mmu_psize_defs[]`.

## Integration Points
- `hash_page_mm()` in `hash_utils.c` dispatches hugetlb faults here when `find_linux_pte()` reports a huge mapping that is not THP.
- Generic hugetlb permission-management code uses the modify_prot start or commit pair.
- The exported `hpage_shift` value informs broader hugetlb default-size policy outside this file.

## Risks
- The comment explicitly notes that 4K-hash hugetlb mappings span several contiguous PxD entries, so the architecture assumes generic MM has already handled young or dirty promotion before hashing.
- Hash and radix share the same public protection-update API but need different commit semantics; the branch on `radix_enabled()` is therefore correctness-critical.
- Default hugepage-size selection is heuristic and depends on the global page-size table being initialized earlier in boot.

## Test/Build Signals
- `hpage_shift` is exported, which makes the selected default visible to other code.
- Hash fault failures return `-1` and are logged by upstream callers through `hash_failure_debug()`.
- Build surface changes under `CONFIG_PPC_64S_HASH_MMU`, `CONFIG_HUGETLB_PAGE`, and page-size configuration choices.
