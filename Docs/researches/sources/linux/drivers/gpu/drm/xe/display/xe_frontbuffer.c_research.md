# Research: sources/linux/drivers/gpu/drm/xe/display/xe_frontbuffer.c

## Purpose
This file implements a Xe-backed Intel frontbuffer object used by shared display code to track display-facing GEM objects and flush activity.

## Important APIs/data structures
- `struct xe_frontbuffer` embeds `struct intel_frontbuffer`, holds the backing `drm_gem_object`, and tracks lifetime with `struct kref`.
- `xe_frontbuffer_get()` creates or returns the frontbuffer associated with a GEM object.
- `xe_frontbuffer_ref()` and `xe_frontbuffer_put()` manage references.
- `xe_frontbuffer_flush_for_display()` provides the display flush callback.
- `xe_display_frontbuffer_interface` publishes the callback table.

## Control flow
Getting a frontbuffer either reuses an existing object-private frontbuffer or allocates a new one, initializes refcounting, stores it on the GEM object, and returns the base pointer. Put drops the kref and clears the GEM object's frontbuffer pointer in the release callback.

## Dependencies
The file depends on DRM GEM objects, the Intel display parent and frontbuffer interfaces, and Xe frontbuffer declarations.

## Integration points
`xe_display.c` installs the frontbuffer interface so shared display code can attach display frontbuffer metadata to Xe GEM objects.

## Risks
The GEM object's frontbuffer pointer and kref lifetime must remain synchronized. The flush callback is currently minimal, so any future cache-management requirement for display-visible writes would need implementation here.

## Test/build signals
Build signal is linkage of `xe_display_frontbuffer_interface`. Runtime signals include correct frontbuffer reuse, no stale GEM object frontbuffer pointers after release, and expected display updates after frontbuffer activity.
