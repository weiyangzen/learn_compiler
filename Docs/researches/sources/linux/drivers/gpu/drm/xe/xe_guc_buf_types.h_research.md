# Research: sources/linux/drivers/gpu/drm/xe/xe_guc_buf_types.h

## Purpose

This header defines the private storage types for the GuC reusable-buffer cache and individual reserved buffers. It intentionally hides the underlying suballocation manager details from most callers.

## Important APIs/Data Structures

- `struct xe_guc_buf_cache` contains a private `struct xe_sa_manager *sam`, the backing suballocation manager.
- `struct xe_guc_buf` contains a private `struct drm_suballoc *sa`, the individual suballocation reference.
- `struct drm_suballoc` and `struct xe_sa_manager` are forward-declared.

## Control Flow

There is no executable flow in this header. `xe_guc_buf.c` initializes the cache manager, stores reservation results in `struct xe_guc_buf`, and later interprets `sa` for release, CPU/GPU address lookup, and sync operations.

## Dependencies

The header depends only on forward declarations, keeping the type surface small. Implementation depends on DRM suballocator and Xe SA manager internals.

## Integration Points

`struct xe_guc_buf_cache` is embedded in `struct xe_guc`. `struct xe_guc_buf` is returned by reservation APIs and used by cleanup classes declared in `xe_guc_buf.h`.

## Risks

The fields are marked private by comment only, not by the C type system. External code could misuse `sam` or `sa` directly if it includes this header, bypassing validity checks and synchronization. A buffer reference is only meaningful with the cache/SA manager that created it.

## Test/Build Signals

Build coverage is provided by GuC buffer API users. Runtime validation is indirect through successful suballocation, flush, sync, and release behavior in `xe_guc_buf.c` and its Kunit test include.
