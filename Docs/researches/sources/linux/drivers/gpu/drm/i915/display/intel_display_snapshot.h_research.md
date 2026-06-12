# Research: sources/linux/drivers/gpu/drm/i915/display/intel_display_snapshot.h

## Purpose
`intel_display_snapshot.h` declares the display diagnostic snapshot lifecycle. It exposes an opaque snapshot object so callers can capture, print, and free display state without depending on the snapshot layout.

## Important APIs/data structures
The header forward-declares `struct drm_printer`, `struct intel_display`, and `struct intel_display_snapshot`. It declares `intel_display_snapshot_capture()`, `intel_display_snapshot_print()`, and `intel_display_snapshot_free()`.

## Control flow
The expected flow is capture, optionally print, then free. NULL snapshots are tolerated by the implementation, allowing callers to handle allocation failure simply.

## Dependencies
The header has minimal dependencies and does not include full DRM or display internals. Full definitions are required only in the implementation and in code that constructs the `struct intel_display` object.

## Integration points
This API integrates with error-state, debug, and logging paths that collect display diagnostics. `drm_printer` lets the same snapshot be printed to debugfs, logs, or other DRM printer backends.

## Risks
The snapshot is opaque, so all ownership must go through the declared lifecycle. Callers must not assume the snapshot remains synchronized with live display state after capture.

## Test/build signals
Build validation is prototype consistency and successful inclusion from diagnostic paths. Runtime validation includes NULL-safe print/free behavior and absence of leaks after capture and free cycles.
