# Research: sources/linux/include/drm/ttm/ttm_kmap_iter.h

## Purpose
Defines the generic iterator interface for temporary local kernel mappings of TTM resources one page at a time.

## Important APIs/Data Structures
`struct ttm_kmap_iter_ops` supplies `map_local`, `unmap_local`, and `maps_tt`. `struct ttm_kmap_iter` embeds a pointer to the ops and is meant to be specialized by TT or IO-resource iterators.

## Control Flow
A caller initializes a resource-specific iterator, maps a page-sized slot into an `iosys_map`, accesses it under kmap-local semantics, and then unmaps it before advancing.

## Dependencies
Depends on Linux types and forward declarations for `struct iosys_map`.

## Integration Points
Integrates BO move, copy, backup, and CPU-access helpers with resource-specific mapping mechanisms without hard-coding TT versus IO aperture details.

## Risks
Mappings are local and short-lived. Forgetting `unmap_local`, using the wrong iterator for TT versus IO memory, or keeping the map past its valid scope can corrupt CPU access.

## Test/Build Signals
Build signals are ops implementation compatibility. Runtime signals include correct page-by-page copies and no mapping leaks or invalid local-map use.
