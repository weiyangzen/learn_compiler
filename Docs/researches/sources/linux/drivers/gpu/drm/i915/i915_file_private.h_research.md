# Research: sources/linux/drivers/gpu/drm/i915/i915_file_private.h

## Purpose
This header defines per-open-file private state for i915 DRM clients. It ties a `drm_file` to the i915 device, context and VM ID namespaces, proto-context handling, BSD engine selection, hang-ban accounting, and client fdinfo accounting.

## Important APIs/Data Structures
- `struct drm_i915_file_private` stores `i915`, a `drm_file`/`rcu_head` union, proto-context lock, proto/context/VM xarrays, `bsd_engine`, ban score/timestamp, and `struct i915_drm_client *client`.
- `proto_context_lock` guards proto-context operations and delayed context finalization.
- `proto_context_xa` stores not-yet-finalized context configuration state.
- `context_xa` stores fully created GEM contexts.
- `vm_xa` stores per-file VM handles.
- Ban scoring constants are `I915_CLIENT_SCORE_HANG_FAST`, `I915_CLIENT_SCORE_CONTEXT_BAN`, and `I915_CLIENT_SCORE_BANNED`.

## Control Flow
The header documents the context creation flow: context creation initially reserves a UABI ID and stores a proto-context. Later lookup first checks the real context xarray; if missing, it finalizes the proto-context under `proto_context_lock` and installs the real context. This avoids mutating complex context parameters on active contexts.

## Dependencies
It includes Linux mutex/types/xarray headers and forward declares the i915 device, DRM file, and DRM client. The actual context and VM types are managed in GEM context code.

## Integration Points
`i915_gem_open()` allocates and initializes this structure for each DRM file, and `i915_driver_postclose()` retrieves it from `file->driver_priv` for context close, client put, RCU free, and deferred object cleanup. GEM context ioctls, VM ioctls, engine selection logic, reset statistics, and fdinfo accounting all use this state.

## Risks
The proto-context path intentionally serializes complex context setup with a broad lock; bypassing it can reintroduce races between context parameter changes and execution. The `file`/`rcu` union means postclose must not use `file` after scheduling RCU free. Ban score thresholds are policy-sensitive and affect userspace ability to submit work after hangs.

## Test/Build Signals
Build coverage comes from GEM context and VM code using the fields. Runtime signals include context create/setparam/finalization, VM create/destroy, file close under RCU, fdinfo client association, and correct banning behavior after repeated hangs.
