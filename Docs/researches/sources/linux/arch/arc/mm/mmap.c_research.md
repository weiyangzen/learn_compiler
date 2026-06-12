# Research: sources/linux/arch/arc/mm/mmap.c

## Purpose
Supplies ARC-specific unmapped-area selection and page-protection lookup, primarily to enforce shared-mapping alignment constraints required by VIPT aliasing caches.

## Important APIs/Data Structures
- `arch_get_unmapped_area()` is the main placement policy hook.
- `protection_map[16]` translates `VM_*` flag combinations to ARC `pgprot_t` values.
- `DECLARE_VM_GET_PAGE_PROT` exposes the protection-map interface to generic MM code.

## Control Flow
- `MAP_FIXED` requests are validated for `MAP_SHARED`/`SHMLBA` alignment and otherwise accepted as-is.
- Non-fixed requests first try a hinted address, then fall back to `vm_unmapped_area()` with `align_offset = pgoff << PAGE_SHIFT`.

## Dependencies
- Depends on generic VMA lookup/unmapped-area helpers and ARC cache aliasing policy from `asm/cacheflush.h`.

## Integration Points
- Used by generic mmap/shmat paths on ARC.
- Protection-map values drive PTE permission encoding for user mappings.

## Risks
- Shared mapping alignment is critical for alias-unsafe VIPT behavior; a broken placement rule can cause cache alias corruption.
- The protection map deliberately maps some write-only combinations to read-enabled permissions, matching Linux semantics but requiring consistency with TLB encoding.

## Test/Build Signals
- Runtime signals include successful shared mappings with correct alignment and expected mmap error returns for invalid `MAP_FIXED` requests.
- Build signal is the generated `vm_get_page_prot` support from the declared protection map.
