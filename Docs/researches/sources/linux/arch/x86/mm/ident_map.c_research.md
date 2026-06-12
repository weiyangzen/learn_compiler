# Research: sources/linux/arch/x86/mm/ident_map.c

## Purpose
Implements helpers for constructing and freeing identity-mapped page tables, shared by compressed-boot and normal-kernel code. It builds temporary or boot-stage mappings where virtual addresses equal physical addresses plus an optional offset.

## Important APIs/data structures
- `struct x86_mapping_info` contract is central: allocator/free callbacks, flags, offset, and large-page policy are consumed throughout.
- `kernel_ident_mapping_init()`: main constructor for a `[pstart, pend)` identity map.
- `kernel_ident_mapping_free()`: recursive teardown for mappings built by this helper.
- Internal builders: `ident_pmd_init()`, `ident_pud_init()`, `ident_p4d_init()`.
- Internal free walkers: `free_pte()`, `free_pmd()`, `free_pud()`, `free_p4d()`.

## Control flow
`kernel_ident_mapping_init()` normalizes the address range with `info->offset`, defaults `kernpg_flag` to `_KERNPG_TABLE`, masks unsupported bits, and walks PGD-sized chunks. For each chunk it either reuses an existing top-level entry or allocates a new page-table page through `info->alloc_pgt_page()`.

Lower levels decide whether to install large mappings. `ident_pud_init()` can emit PUD leaf mappings when `direct_gbpages` is allowed, the requested interval is fully PUD-aligned, and there is no existing mapping to overwrite. Otherwise it allocates or reuses lower PMD tables and fills PMD leaf entries through `ident_pmd_init()`.

`kernel_ident_mapping_free()` recursively walks present entries and frees only non-leaf descendants before releasing the current table page via the callback. L5 paging is handled explicitly by freeing P4D pages only when they are not folded.

## Dependencies
- x86 page-table helpers/macros: `pgd/p4d/pud/pmd_offset`, `*_present`, `*_leaf`, `*_addr_end`, `pgtable_l5_enabled()`.
- Caller-provided allocation and free callbacks in `x86_mapping_info`.
- Global kernel page-table bitmasks such as `__default_kernel_pte_mask` and `_PAGE_NOPTISHADOW`.

## Integration points
- Included directly by `init_64.c`, and designed for reuse by boot/compressed environments.
- Supports boot-time identity mappings, extra low-memory mappings, and trampoline-style temporary page tables.
- Uses `_PAGE_NOPTISHADOW`, so it participates in PTI-shadow exclusion for these temporary mappings.

## Risks
- The helpers must never overwrite existing mappings with incompatible attributes; the code relies on alignment and presence checks to avoid that.
- Partial allocation failure returns `-ENOMEM` without local rollback, so callers must own cleanup.
- Folded-vs-unfolded top-level behavior is architecture-sensitive; incorrect assumptions here would corrupt early page tables.

## Test/build signals
- Sensitive to 4-level versus 5-level paging and `direct_gbpages` policy.
- Runtime verification usually comes indirectly through successful boot, trampoline use, and any caller that allocates/frees temporary identity maps without leaking page tables.
