# Research: sources/linux/drivers/gpu/drm/i915/gt/intel_workarounds.h

## Purpose
Public interface for i915 GT, engine, context, and whitelist workaround management. It lets other i915 GT code initialize, apply, verify, and free workaround lists without exposing the large platform-specific implementation.

## Important APIs/Data Structures
- `intel_wa_list_free(struct i915_wa_list *wal)`: releases the dynamic workaround array and clears the container.
- `intel_engine_init_ctx_wa()` and `intel_engine_emit_ctx_wa()`: context workaround setup and request-time emission.
- `intel_gt_init_workarounds()`, `intel_gt_apply_workarounds()`, `intel_gt_verify_workarounds()`: GT/global workaround lifecycle.
- `intel_engine_init_whitelist()` and `intel_engine_apply_whitelist()`: non-privileged register whitelist lifecycle.
- `intel_engine_init_workarounds()`, `intel_engine_apply_workarounds()`, `intel_engine_verify_workarounds()`: per-engine workaround lifecycle.

## Control Flow
This header has no runtime flow beyond the inline free helper. Callers allocate or own `struct i915_wa_list` instances inside GT/engine objects, pass them through init/apply/verify functions implemented in `intel_workarounds.c`, then call `intel_wa_list_free()` during teardown.

## Dependencies
- Includes `<linux/slab.h>` for `kfree()`.
- Includes `intel_workarounds_types.h` for `struct i915_wa_list`.
- Forward-declares i915 request, engine, GT, and private device types to keep compile dependencies narrow.

## Integration Points
- Included by GT initialization, engine initialization, reset, PM restore, and selftest code that needs workaround entry points.
- The inline free helper is part of engine/GT object cleanup, matching the dynamic allocation behavior in the implementation file.

## Risks
- API ordering matters: applying or verifying before the corresponding init produces empty or stale lists.
- The free helper zeroes the whole list, so callers must not retain pointers into `wal->list`.
- Header changes ripple across core GT paths because these functions sit on init, reset, and restore boundaries.

## Test/Build Signals
- Compile signals include incomplete type use, prototype mismatch, or missing include coverage.
- Runtime validation comes indirectly from workload stability after reset/resume and from workaround verification selftests.
