# Research: sources/linux/arch/powerpc/include/asm/book3s/64/hash-64k.h

## Purpose
Defines 64-bit Book3S hash-MMU geometry and helper logic for 64K base pages, including combo-page and subpage-hash metadata. It is the 64K counterpart to `hash-4k.h`.

## Important APIs/Data Structures
Important definitions are the `H_*INDEX_SIZE` constants, `H_MAX_PHYSMEM_BITS`, `H_PAGE_COMBO/H_PAGE_4K_PFN/H_PAGE_HASHPTE`, pkey bit mappings, fragment sizes, `__real_pte()`, HIDX nibble helpers, `hash__remap_4k_pfn()`, HPTE slot-array accessors, and THP helper declarations.

## Control Flow
Runtime helpers decode real PTE state differently from the 4K case because one Linux PTE can describe 64K mappings with 4K subpage hash metadata. HIDX nibble packing/unpacking tracks per-subpage hash-slot placement, and remap helpers reject invalid combinations before delegating to the generic remap path.

## Dependencies
Depends on the common hash-mode infrastructure, `asm/errno.h`, and 64K-page configurations, with optional THP/HUGETLB branches. Its behavior is tightly coupled to how PPC64 hash mode overloads PTE bits for 64K and combo-page semantics.

## Integration Points
Used through `book3s/64/hash.h` and ultimately by PPC64 hash page-table and fault code. It also informs remap, THP collapse, and HPTE tracking behavior on 64K-hash systems.

## Risks
The packed HIDX/subpage representation is easy to corrupt, especially across update and flush paths. Combo-page semantics and 4K remaps inside a 64K-base system are another source of complexity and regression risk.

## Test/Build Signals
Build signals are successful 64K hash-mode compilation with optional THP/HUGETLB configs. Runtime signals include correct subpage hashing, 4K PFN remaps, and hugepage behavior on 64K hash kernels.
