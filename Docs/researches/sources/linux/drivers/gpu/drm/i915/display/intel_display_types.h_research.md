# Research: sources/linux/drivers/gpu/drm/i915/display/intel_display_types.h

## Purpose
`intel_display_types.h` defines the central display object model for the i915 display driver. It extends DRM core objects with Intel-specific state for framebuffers, encoders, connectors, panels, atomic commits, CRTCs, planes, DisplayPort, HDMI, HDCP, PSR, watermarks, scalers, power sequencing, and conversion helpers.

## Important APIs/data structures
Major types include `struct intel_framebuffer`, `struct intel_encoder`, `struct intel_connector`, `struct intel_digital_connector_state`, `struct intel_atomic_state`, `struct intel_plane_state`, `struct intel_crtc_state`, `struct intel_crtc`, `struct intel_plane`, `struct intel_hdmi`, `struct intel_dp`, `struct intel_digital_port`, `struct intel_dp_mst_encoder`, and `struct intel_colorop`.

Important enums include `intel_output_type`, `hdmi_force_audio`, `intel_broadcast_rgb`, `intel_hotplug_state`, `drrs_type`, `intel_panel_replay_dsc_support`, `intel_output_format`, `intel_pipe_crc_source`, `drrs_refresh_rate`, and `intel_flipq_id`.

The header also supplies conversion and state access helpers such as `to_intel_crtc()`, `to_intel_plane()`, `to_intel_encoder()`, `to_intel_framebuffer()`, `intel_atomic_get_new_crtc_state()`, `intel_atomic_get_new_plane_state()`, `intel_crtc_has_dp_encoder()`, `intel_crtc_needs_modeset()`, `intel_crtc_needs_fastset()`, `to_intel_frontbuffer()`, and the generic `to_intel_display()` macro.

## Control flow
Most of the file is data layout and inline conversion logic. Function-pointer fields in `struct intel_encoder`, `struct intel_plane`, `struct intel_dp`, and `struct intel_digital_port` define runtime polymorphism for platform and connector behavior. Inline helpers perform type conversions, choose attached DP/HDMI objects, query output type bits, and wrap DRM atomic state accessors with Intel-specific container conversions.

## Dependencies
The header depends heavily on DRM core headers, DP/MST/tunnel helpers, DSC, color operations, vblank work, HDCP UAPI, i915 GTT view types, BIOS structures, display limits, display power, DPLL management, DSI VBT definitions, and watermark types. It assumes common display enums such as pipe, plane, port, transcoder, power domain, and aux channel are available through included i915 headers.

## Integration points
Almost every display subsystem uses this header. Atomic check/commit paths read and write `intel_atomic_state`, `intel_crtc_state`, and `intel_plane_state`. Connector and encoder implementations fill function pointers. DP, HDMI, MST, PSR, HDCP, backlight, panel, watermark, scaler, FBC, VRR, DSC, and DSB code all store shared state here. The `to_intel_display()` generic macro is a key integration point for converting many display object pointers back to the owning display instance.

## Risks
This header has very high coupling and ABI-like internal importance. Adding fields can affect memory layout and initialization requirements across many subsystems. State duplication, reset recovery, atomic commits, and hardware readout depend on clear separation between UAPI state and hardware state. Function pointers must be initialized for the relevant output/plane type before use. Inline helpers assume object embedding relationships are correct; misuse can lead to invalid container conversions.

## Test/build signals
Build coverage is broad because most display C files include this header. Compile failures reveal missing declarations or type conflicts quickly. Runtime validation comes from atomic modeset tests, hotplug, DP/HDMI link training, PSR/DRRS/VRR/DSC behavior, watermark programming, plane updates, suspend/resume, reset restore, and state-checker diagnostics. Changes should be tested with lockdep and KMS test suites because the structures cross many ownership and locking domains.
