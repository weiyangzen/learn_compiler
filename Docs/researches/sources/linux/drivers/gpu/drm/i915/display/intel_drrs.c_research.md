# Research: sources/linux/drivers/gpu/drm/i915/display/intel_drrs.c

## Purpose
`intel_drrs.c` implements Display Refresh Rate Switching, a panel power-saving feature that downclocks internal panels to a lower refresh rate after frontbuffer activity becomes idle and upclocks on new activity.

## Important APIs/data structures
Exports include `intel_drrs_type_str()`, `intel_cpu_transcoder_has_drrs()`, `intel_drrs_is_active()`, `intel_drrs_activate()`, `intel_drrs_deactivate()`, `intel_drrs_invalidate()`, `intel_drrs_flush()`, and debugfs setup helpers. It uses `crtc->drrs` fields for mutex, delayed work, CPU transcoder, M/N timing values, frontbuffer masks, busy bits, and current refresh rate.

## Control flow
Activation checks `has_drrs`, hardware active state, and joiner-primary status. It stores transcoder/timing data, computes frontbuffer coverage for joined pipes, clears busy bits, and schedules delayed downclock work. Frontbuffer invalidate/flush paths intersect incoming frontbuffer bits with each CRTC's DRRS mask, mark activity busy or idle, force high refresh immediately, and schedule or cancel the one-second delayed low-refresh transition. Deactivation restores high refresh, invalidates the active transcoder, clears masks, and cancels work.

## Dependencies
The file depends on debugfs, DRM logging, atomic state helpers, display register access, transcoder M/N programming helpers, frontbuffer tracking, panel DRRS type queries, and display register definitions.

## Integration points
Frontbuffer tracking calls `intel_drrs_invalidate()` and `intel_drrs_flush()`. Modeset enable/disable paths call activation/deactivation based on CRTC state. Debugfs exposes CRTC status/control and connector DRRS type.

## Risks
Concurrency is protected by `crtc->drrs.mutex`; missed locking could race delayed work and frontbuffer events. Incorrect frontbuffer masks with joined pipes can downclock while a secondary pipe is active. Debugfs manual control waits for commit completion but still depends on active state.

## Test/build signals
Runtime signals include debugfs `i915_drrs_status`, visible high-to-low refresh transitions after idle, immediate high refresh on rendering, and stable behavior across modeset, joiner, and panel DRRS type combinations.
