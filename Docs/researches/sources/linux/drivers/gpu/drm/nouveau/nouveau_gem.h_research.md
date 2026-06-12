# Research: sources/linux/drivers/gpu/drm/nouveau/nouveau_gem.h

## Purpose
`nouveau_gem.h` declares Nouveau GEM object helpers, GEM ioctl entry points, and DMA-BUF/PRIME integration hooks.

## Important APIs/Data Structures
The central helper is `nouveau_gem_object()`, which converts a `drm_gem_object` into the containing `struct nouveau_bo`. It exports `nouveau_gem_object_funcs`, BO creation through `nouveau_gem_new()`, object open/close/free functions, legacy GEM ioctls, and PRIME pin/unpin/export/import helpers.

## Control Flow
The header is declarative: GEM users call into `nouveau_gem.c` for creation and legacy ioctls, while DRM GEM object callbacks call the listed open/close/free/PRIME functions.

## Dependencies
It includes `nouveau_drv.h` and `nouveau_bo.h`, and depends on DRM GEM, DMA-BUF attachment/sg-table, and Nouveau BO/domain UAPI definitions.

## Integration Points
`nouveau_gem_object_funcs` is installed on Nouveau BO-backed GEM objects. TTM, PRIME, legacy pushbuf validation, CPU prep/fini, and info ioctls all use this header boundary.

## Risks
The container conversion assumes every GEM object passed through these APIs is a Nouveau BO. PRIME export/import must respect `no_share` and reservation-object ownership established by the implementation.

## Test/Build Signals
Build signals are successful references from GEM, PRIME, and DRM object callback tables. Runtime signals include creating handles, mapping objects, and importing/exporting dma-bufs without domain or reservation errors.
