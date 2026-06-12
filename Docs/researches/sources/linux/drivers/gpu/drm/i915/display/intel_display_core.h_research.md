# Research: sources/linux/drivers/gpu/drm/i915/display/intel_display_core.h

## Purpose
This header defines the central `struct intel_display` state aggregate and the core function-table/state structures used by the i915 display subsystem. It collects platform identity, runtime device information, workqueues, locks, power, IRQ, hotplug, watermarks, audio, DPLL/CDCLK, VBT, and global state into one display-private object.

## Important APIs/Data Structures
- `struct intel_display_funcs`: top-level hardware readout and CRTC enable/disable hooks.
- `struct intel_wm_funcs`: legacy and atomic watermark calculation/programming hooks.
- `struct intel_audio`, `struct intel_audio_state`: display audio component state.
- `struct intel_dpll_global`: global DPLL manager, lock, reference clocks, and PLL state array.
- `struct intel_hotplug`: HPD work, storm tracking, masks, polling, and DP workqueue state.
- `struct intel_vbt_data`: parsed VBT/BDB display configuration and SDVO mapping data.
- `struct intel_wm`: watermark latency tables, current HW state, mutex, and IPC status.
- `struct intel_display`: the top-level display object used throughout the subsystem.

## Control Flow
This header defines state rather than running code. Runtime flow is organized around nested substructures: probe code fills `display->info`, initializes function tables and locks, and allocates workqueues; modeset paths use `funcs.display`, `funcs.cdclk`, `funcs.dpll`, `funcs.wm`, and related state; IRQ and hotplug paths synchronize through `display->irq.lock` and `display->hotplug` work items; suspend/resume paths store DRM atomic state in `display->restore`.

## Dependencies
- Linux list, lock, waitqueue, workqueue, and type headers.
- DRM connector and modeset-lock headers.
- Display subsystem headers for CDCLK, device info, limits, params, power, DMC wake locks, DPLL, FBC, global state, GMBUS, opregion, PCH, and watermark types.

## Integration Points
- Owned and allocated by `intel_display_device_probe()` and later initialized by `intel_display_driver_*()` staged probe calls.
- Used by nearly every display module as the shared root for DRM backpointer, platform flags, runtime masks, register offsets, power domains, IRQ masks, locks, and helper function tables.
- `display->parent` is the parent/core-driver interface boundary.

## Risks
- This is a heavily coupled state object; changes to field names, locks, or nesting can break many modules.
- Locking comments are part of the contract, especially for DPLL, GMBUS, watermark, IRQ, PPS, HDCP, and power-state fields.
- Lifetime is staged: some subfields are valid only after specific probe phases, so call sites must respect initialization order.
- The visible duplicate `int_crt_support` bitfield in `struct intel_vbt_data` is a build/maintenance signal to verify this subset snapshot against upstream expectations.

## Test/Build Signals
- Compile coverage is broad because this header is included by many display sources.
- Runtime validation comes from staged probe/remove, suspend/resume, hotplug, modeset, watermark, and IRQ tests.
- Lockdep and DRM display state warnings are important for catching misuse of the shared state and locks.
