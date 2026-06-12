# Research: sources/linux/drivers/gpu/drm/imagination/pvr_power.h

## Purpose

This header declares the PowerVR power-management interface used across the driver. It exposes watchdog lifecycle, device-lost reporting, idle checks, runtime PM callbacks, reset, runtime power reference helpers, power-domain lifecycle, and platform-specific power-sequence operations.

## Important APIs/Data Structures

- `pvr_watchdog_init()` and `pvr_watchdog_fini()` manage delayed watchdog work stored in the device object.
- `pvr_device_lost()` marks the GPU unusable and initiates DRM unplug behavior in the implementation.
- `pvr_power_is_idle()`, `pvr_power_device_suspend()`, `pvr_power_device_resume()`, and `pvr_power_device_idle()` form the runtime PM-facing API.
- `pvr_power_reset()` performs soft or hard GPU reset depending on the `hard_reset` argument.
- `pvr_power_get()` and `pvr_power_put()` are inline wrappers around `pm_runtime_resume_and_get()` and `pm_runtime_put()` for the DRM device.
- `struct pvr_power_sequence_ops` abstracts platform power sequencing with `init`, `power_on`, and `power_off` callbacks. The header exports manual and pwrseq implementations.

## Control Flow

- Device initialization code initializes power domains, selects or initializes a `pvr_power_sequence_ops` implementation, and sets up the watchdog.
- Callers needing the GPU powered call `pvr_power_get()` and later `pvr_power_put()`, allowing runtime PM to resume or idle the platform.
- Runtime PM invokes the suspend/resume/idle callbacks declared here; those callbacks coordinate firmware and platform power state in `pvr_power.c`.
- Error recovery code calls `pvr_power_reset()`, with `hard_reset = false` for firmware-mediated recovery attempts and `hard_reset = true` when firmware may be unresponsive.

## Dependencies

- The header includes `pvr_device.h` so inline helpers can convert `struct pvr_device` to `struct drm_device`.
- It depends on Linux mutex and runtime PM headers for declarations used by callers and inline power-reference helpers.
- Platform power sequencing depends on implementation-side clock/reset or pwrseq support, but consumers use only the abstract `pvr_power_sequence_ops` shape.

## Integration Points

- Probe and remove paths use power-domain and watchdog init/fini declarations.
- Firmware, MMU, queue, and watchdog code call `pvr_power_reset()` or `pvr_device_lost()` when recovery is needed.
- Submit and firmware command paths can use `pvr_power_get()`/`pvr_power_put()` to keep hardware active for a bounded operation.
- Device data tables select either `pvr_power_sequence_ops_manual` or `pvr_power_sequence_ops_pwrseq` according to platform requirements.

## Risks

- `pvr_power_get()` returns runtime PM errors directly; callers must not assume the GPU is powered after a nonzero return.
- `pvr_power_put()` is asynchronous with respect to autosuspend policy and only drops a runtime PM reference. Callers must keep their own critical sections bounded correctly.
- `pvr_power_reset()` can mark the device lost on hard reset failure, so callers should be prepared for subsequent DRM device entry or command submission to fail with `-EIO`.
- The power-sequence abstraction requires every selected implementation to provide compatible init/on/off semantics; mismatched platform data can leave clocks, resets, or sequencer state inconsistent.

## Test/Build Signals

- Build signal: all users should compile through this header without depending on private watchdog or reset internals.
- Runtime signal: balanced `pvr_power_get()`/`pvr_power_put()` calls should produce expected runtime PM usage counts and no suspend while work is active.
- Platform signal: both manual and pwrseq operation tables should be selectable and should execute init, power on, and power off successfully on their intended hardware descriptions.
- Recovery signal: injected firmware failures should route through `pvr_power_reset()` and eventually either restart firmware or call `pvr_device_lost()`.
