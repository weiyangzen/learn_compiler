# Research: sources/linux/arch/arm64/mm/pageattr.c

## Purpose
This file implements ARM64 kernel page-attribute changes. It updates permissions on vmalloc mappings and, when needed, matching direct-map aliases; toggles page validity for debug-pagealloc style use; exposes direct-map helpers; and provides a realm-specific backend for the generic memory encryption API.

## Important APIs/Data Structures
- `struct page_change_data` carries set/clear masks through a page-table walk.
- `pageattr_ops` defines `pud`, `pmd`, and `pte` callbacks for `walk_kernel_page_table_range_lockless()`.
- Public permission APIs: `set_memory_ro()`, `set_memory_rw()`, `set_memory_nx()`, `set_memory_x()`, `set_memory_valid()`.
- Direct-map helpers: `set_direct_map_invalid_noflush()`, `set_direct_map_default_noflush()`, `set_direct_map_valid_noflush()`, `kernel_page_present()`, and `__kernel_map_pages()` under debug-pagealloc.
- Realm integration: `realm_register_memory_enc_ops()` registers `realm_crypt_ops` backed by `__set_memory_enc_dec()`.
- Global policy bit `rodata_full` influences whether direct-map aliases are also modified.

## Control Flow
- Attribute change requests first validate that the target range belongs to a single `VM_ALLOC` vmalloc area and is not a huge-vmap region.
- `change_memory_common()` optionally mirrors RO/RW changes into the direct map when `rodata_full` is active, clears lazy aliases with `vm_unmap_aliases()`, then calls `__change_memory_common()`.
- `__change_memory_common()` delegates to `update_range_prot()`, which first asks `mmu.c` to split any large kernel leaves, then walks and rewrites page-table entries locklessly in lazy MMU mode.
- TLB invalidation is skipped only for the present-invalid to present-valid special case.
- Realm share/protect changes additionally mark pages invalid first, invoke RSI firmware operations, then restore valid mappings.
- `kernel_page_present()` walks the kernel linear map manually to determine whether a page is currently valid.

## Dependencies
- Generic MM walking, vmalloc, and scheduler headers.
- ARM64 cache/TLB/page-protection helpers and KFENCE hooks.
- `split_kernel_leaf_mapping()` from `mmu.c`.
- Realm firmware interface through `rsi_set_memory_range_protected()` and `rsi_set_memory_range_shared()`.
- Generic memory encryption dispatcher from `mem_encrypt.c`.

## Integration Points
- This is the main ARM64 backend for runtime kernel text/data permission changes on vmalloc mappings.
- Works with direct-map management for debug-pagealloc, KFENCE, rodata hardening, and realm protected/shared state transitions.
- Registers the realm encryption backend used by `set_memory_encrypted()` and `set_memory_decrypted()`.

## Risks
- The code assumes callers only operate on vmalloc areas with page-granular mappings; unexpected huge-vmap input is rejected.
- Direct-map alias handling is conditional and recursive for read-only changes, so mistakes can leave alias permissions inconsistent.
- Realm transitions deliberately break mappings before firmware calls to avoid stale TLB or RIPAS issues; changing that ordering would be dangerous.
- `kernel_page_present()` is a manual walker and must stay consistent with page-table format changes.

## Test/Build Signals
- Runtime warnings cover partial overlaps, misaligned updates, impossible walk sizes, and realm encryption failures.
- `CONFIG_DEBUG_PAGEALLOC` adds the legacy `__kernel_map_pages()` hook, which is a useful integration signal for debug builds.
- Success depends on `split_kernel_leaf_mapping()` being able to split the target range; failures return explicit errors rather than silently proceeding.
