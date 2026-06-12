# Research: sources/linux/drivers/gpu/drm/i915/gvt/display.h

## Purpose
`display.h` declares GVT virtual display data structures, port/EDID helpers, and display emulation APIs.

## Important APIs and Data Structures
Important definitions include `DPCD_SIZE`, `SBI_REG_MAX`, `intel_vgpu_port()`, `intel_vgpu_has_monitor_on_port()`, `intel_vgpu_port_is_dp()`, AUX constants, `enum intel_gvt_plane_type`, `enum intel_vgpu_port_type`, `enum intel_vgpu_edid`, `struct intel_vgpu_dpcd_data`, `struct intel_vgpu_port`, `struct intel_vgpu_vblank_timer`, and SBI storage structures. Inline helpers map EDID IDs to strings and x/y resolutions. Declared functions cover vblank, display init/reset/cleanup, and pipe-enabled checks.

## Control Flow
The header provides no standalone flow. Callers use the macros to inspect per-port monitor state and call display lifecycle functions during vGPU create, reset, service, and teardown.

## Dependencies
It depends on Linux hrtimer and type definitions and on externally defined `struct intel_vgpu_edid_data` in the wider GVT code.

## Integration Points
`display.c`, dmabuf plane decoding, command parser display-flip handling, and other GVT display/interrupt code rely on these shared structures and constants.

## Risks
Port state is considered connected when EDID storage exists and `data_valid` is true, so allocation/cleanup bugs change monitor detection. EDID resolution helpers return zero or empty string on invalid IDs; callers must validate IDs before using them for geometry.

## Test and Build Signals
Compile-time users verify struct and API compatibility. Runtime evidence is visible through display initialization, hotplug/vblank emulation, and valid EDID selection.
