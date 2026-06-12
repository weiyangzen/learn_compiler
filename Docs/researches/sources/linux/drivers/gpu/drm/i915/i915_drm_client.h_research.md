# Research: sources/linux/drivers/gpu/drm/i915/i915_drm_client.h

## Purpose
This header defines the client-accounting object used to associate GEM contexts, internal objects, and accumulated runtime statistics with a DRM file. It also exposes fdinfo and object-accounting helper APIs.

## Important APIs/Data Structures
- `I915_LAST_UABI_ENGINE_CLASS` currently aliases `I915_ENGINE_CLASS_COMPUTE`, sizing arrays for all UABI engine classes.
- `struct i915_drm_client` contains a `kref`, a spinlock-protected context list, optional procfs object list and lock, and `past_runtime[]` counters.
- `i915_drm_client_get()`/`i915_drm_client_put()` manage references.
- `i915_drm_client_alloc()` creates a client.
- `i915_drm_client_fdinfo()` emits fdinfo statistics.
- Object helpers are real declarations under `CONFIG_PROC_FS` and no-op inline stubs otherwise.

## Control Flow
The header itself provides inline reference helpers and compile-time selection for procfs-dependent object tracking. Callers create a client at file open, attach contexts/objects during context setup, accumulate runtime from closed contexts, and drop the client at file close.

## Dependencies
It includes Linux kref/list/spinlock headers, i915 UAPI definitions for engine class constants, file-private declarations, GEM object types, and intel context types. The header is mutually close to `i915_file_private.h`; it includes that header because file-private code stores a client pointer.

## Integration Points
`drm_i915_file_private` owns a pointer to this client. GEM context code links contexts onto `ctx_list` and updates `past_runtime`. fdinfo reporting in the DRM driver calls `i915_drm_client_fdinfo()`. Internal context allocations can be reported through `i915_drm_client_add_context_objects()`.

## Risks
The engine-class array size depends on UAPI class ordering; adding a new UABI class requires updating `I915_LAST_UABI_ENGINE_CLASS` and fdinfo class names. Procfs-disabled builds intentionally drop object accounting, so users of object helpers must not rely on side effects.

## Test/Build Signals
Builds with and without `CONFIG_PROC_FS` should both compile. Runtime fdinfo should expose engine and memory accounting when procfs is enabled, and file close should release the final client reference.
