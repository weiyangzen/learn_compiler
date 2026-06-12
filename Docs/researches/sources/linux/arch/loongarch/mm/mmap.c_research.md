# Research: sources/linux/arch/loongarch/mm/mmap.c

## Purpose
This file implements LoongArch-specific virtual-address selection for `mmap()`, cache-alias-aware shared mapping alignment, and basic physical-range validation helpers for `/dev/mem` and direct-map address checks.

## Important APIs/data structures
- `arch_get_unmapped_area()` / `arch_get_unmapped_area_topdown()`.
- Shared implementation `arch_get_unmapped_area_common(...)`.
- `__virt_addr_valid(volatile void *kaddr)`.
- `valid_phys_addr_range(phys_addr_t addr, size_t size)`.
- `valid_mmap_phys_addr_range(unsigned long pfn, size_t size)`.
- Uses `struct vm_unmapped_area_info` and `struct vm_area_struct`.

## Control flow
- `arch_get_unmapped_area_common()` rejects requests larger than `TASK_SIZE`.
- `MAP_FIXED` requests are validated for range fit and, for shared mappings, cache-colour alignment (`SHMLBA`/`SHM_ALIGN_MASK`).
- For non-fixed mappings it optionally colour-aligns requested addresses when a file mapping or shared mapping may alias in cache.
- If the requested address does not fit, it fills `vm_unmapped_area_info` and asks `vm_unmapped_area()` to search either top-down or bottom-up.
- The top-down path falls back to bottom-up if it fails, matching generic mmap behavior.
- `__virt_addr_valid()` special-cases KFENCE addresses, then checks whether the virtual address lies inside the kernel linear map and maps a valid PFN.
- Physical-range validators consult memblock coverage and processor physical-address bit limits.

## Dependencies
- Generic Linux VMA search and hugetlb alignment helpers.
- LoongArch address layout constants such as `TASK_SIZE`, `PAGE_OFFSET`, `vm_map_base`, and `PHYSADDR()`.
- Memblock queries and KFENCE address predicates.

## Integration points
- Used by the core mmap subsystem for user address selection on LoongArch.
- `/dev/mem` and similar raw-physical consumers rely on the physical-range validation helpers.
- Shared-memory and file-backed mappings inherit LoongArch cache aliasing rules through this file.

## Risks
- Cache-colour alignment only applies under selected conditions; mistakes would show up as aliasing bugs rather than immediate failures.
- `__virt_addr_valid()` treats all direct-map addresses below `vm_map_base` uniformly; special carveouts depend on PFN validity and KFENCE exceptions.
- Physical validation based on memblock metadata can return false negatives across adjacent regions with differing attributes.

## Test/build signals
- Runtime signals: successful `mmap()` placement for shared mappings, top-down fallback behavior, valid `/dev/mem` range rejection, and correct `virt_addr_valid()` behavior.
- Export signal: `__virt_addr_valid` is exported GPL-only.
