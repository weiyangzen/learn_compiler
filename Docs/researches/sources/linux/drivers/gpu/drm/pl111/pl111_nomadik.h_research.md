# Research: sources/linux/drivers/gpu/drm/pl111/pl111_nomadik.h

## Purpose
This header exposes the Nomadik-specific PL111 initialization hook to the generic PL111 driver while compiling to a no-op on non-Nomadik builds.

## Important APIs/data structures
- `pl111_nomadik_init(struct drm_device *dev)` is declared when `CONFIG_ARCH_NOMADIK` is enabled.
- A static inline empty `pl111_nomadik_init()` is provided otherwise, allowing call sites to remain unconditional.
- The header forward-declares `struct device`, although the public API actually takes `struct drm_device *`.

## Control flow
There is no runtime control flow in the header. Compile-time control flow selects the external declaration for Nomadik builds or the inline stub for all other builds.

## Dependencies
The interface depends on `struct drm_device` being visible to the including translation unit. The file itself does not include a DRM header, so callers must include suitable DRM declarations before using the prototype.

## Integration points
`pl111_drv.c` includes this header and calls `pl111_nomadik_init()` unconditionally during probe. The matching implementation is in `pl111_nomadik.c` for Nomadik-enabled builds.

## Risks
The include guard closes before the declarations, so repeated inclusion can repeat the conditional declarations or inline stub. The file also forward-declares `struct device` rather than `struct drm_device`, relying on other includes to provide the relevant type. These are source hygiene risks for future edits.

## Test/build signals
Successful non-Nomadik builds prove the stub path works. Successful Nomadik builds prove the external symbol declaration matches the exported implementation. Header self-sufficiency is weak and would be caught by compiling a file that includes only this header before any DRM declarations.
