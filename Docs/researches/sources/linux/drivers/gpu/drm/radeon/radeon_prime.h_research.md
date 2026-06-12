# Research: sources/linux/drivers/gpu/drm/radeon/radeon_prime.h

## Purpose

`radeon_prime.h` is the private declaration header for Radeon PRIME dma-buf/GEM sharing support. It exposes the Radeon PRIME helper functions implemented in `radeon_prime.c` and expected by the driver's GEM/PRIME integration code.

## Important APIs/Data Structures

- Declared APIs include `radeon_gem_prime_export`, `radeon_gem_prime_get_sg_table`, `radeon_gem_prime_pin`, `radeon_gem_prime_unpin`, `radeon_gem_prime_vmap`, `radeon_gem_prime_vunmap`, and `radeon_gem_prime_import_sg_table`.
- The declarations use DRM and dma-buf types: `struct drm_gem_object`, `struct drm_device`, `struct dma_buf`, `struct dma_buf_attachment`, and `struct sg_table`.
- `radeon_gem_prime_vmap` and `radeon_gem_prime_vunmap` are declared here but are not implemented in the listed `radeon_prime.c`, so their definitions must come from another compiled source or be unused/configuration-dependent outside this subset.
- The include guard is `__RADEON_PRIME_H__`.

## Control Flow

This header has no executable control flow. It defines the function surface through which other Radeon driver code can request PRIME export/import, scatter-gather table generation, pin/unpin, and virtual mapping helpers.

## Dependencies

The header assumes relevant DRM, dma-buf, and scatter-gather structure declarations are visible to includers. It does not include those headers itself, so include ordering is part of its contract. Its declarations correspond mainly to implementations in `radeon_prime.c`.

## Integration Points

- Radeon GEM object function tables and DRM driver PRIME hooks can include this header to bind function pointers.
- `radeon_prime.c` includes it to validate implementation prototypes.
- The import/export declarations bridge Radeon BO management to generic DRM PRIME dma-buf infrastructure.

## Risks

- Missing local includes mean a new includer may fail to compile unless it already includes DRM/dma-buf type declarations.
- Prototype drift between this header and the implementation would break PRIME hook wiring.
- The declared-but-not-implemented-in-this-file vmap/vunmap functions are a dependency risk if build configuration expects local definitions from this subset only.

## Test/Build Signals

- Build signals include clean compilation of all files that include `radeon_prime.h` and successful symbol resolution for every declared function used by the driver.
- Runtime signals belong to the implementation hooks: PRIME buffer export/import, pin/unpin balance, and any vmap/vunmap users resolving to valid implementations.
