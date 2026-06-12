# Research: sources/linux/include/drm/ttm/ttm_caching.h

## Purpose
Defines TTM page caching modes and the helper that maps them to page protection attributes.

## Important APIs/Data Structures
`enum ttm_caching` has cached, write-combined, and uncached modes, with `TTM_NUM_CACHING_TYPES` set to 3. `ttm_prot_from_caching()` converts a caching mode and base `pgprot_t` into the desired protection.

## Control Flow
Callers store a caching mode in TT or pool state, then derive CPU mapping page protections before mapping pages into kernel or userspace address spaces.

## Dependencies
Depends on Linux page protection types.

## Integration Points
Integrates TT page allocation, pool selection, and BO mmap/kmap code with architecture-specific cache attributes.

## Risks
Wrong caching mode can cause coherency bugs or severe performance loss. The enum count must stay aligned with pool arrays indexed by caching type.

## Test/Build Signals
Build signals include enum and helper availability. Runtime signals include correct cache attributes on BO mappings and no CPU/GPU coherency artifacts.
