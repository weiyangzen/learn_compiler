# Research: sources/linux/drivers/gpu/drm/panthor/panthor_drv.h

## Purpose
Provides the small cross-file declaration for the Panthor module parameter controlling transparent hugepage use for GEM backing storage.

## Important APIs and Data Structures
Declares `extern bool panthor_transparent_hugepage;`. The variable is defined in `panthor_drv.c` when `CONFIG_TRANSPARENT_HUGEPAGE` is enabled and consumed by `panthor_gem.c`.

## Control Flow
There is no executable flow. The value is read during GEM initialization to decide whether to attempt `drm_gem_huge_mnt_create()`.

## Dependencies
Depends on the definition in `panthor_drv.c` and conditional compilation around transparent hugepage support. Consumers must only use it when the relevant config path makes sense.

## Integration Points
Included by `panthor_gem.c`. The module parameter is exposed as `transparent_hugepage` in `panthor_drv.c`, allowing driver load-time control over hugepage-backed GEM allocation.

## Risks
This header declares the symbol unconditionally while the definition is inside a transparent-hugepage config block; current consumers guard use with `IS_ENABLED(CONFIG_TRANSPARENT_HUGEPAGE)`. New unguarded users could create link or compile problems depending on configuration.

## Test and Build Signals
Build with and without `CONFIG_TRANSPARENT_HUGEPAGE` validates guarded use. Runtime signal is the GEM init log indicating whether transparent hugepage backing is used or skipped.
