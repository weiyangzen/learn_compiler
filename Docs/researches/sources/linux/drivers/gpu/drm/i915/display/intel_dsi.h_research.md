# Research: sources/linux/drivers/gpu/drm/i915/display/intel_dsi.h

## Purpose
`intel_dsi.h` defines the core MIPI DSI display structures and shared helper prototypes for i915.

## Important APIs/data structures
`struct intel_dsi` embeds `struct intel_encoder` and stores DSI hosts, runtime PM references, GPIO descriptors, attached connector, active ports/phys, virtual channel, operation mode, lane count, I2C bus, pixel format, video mode, low-power/packet flags, escape clock divisor, dual-link data, DPHY timing registers, timeout counts, pixel clock, burst ratio, and panel/backlight delays. `struct intel_dsi_host` wraps `struct mipi_dsi_host`, back-points to `intel_dsi`, stores port, and owns a synthetic `mipi_dsi_device`.

## Control flow
The structure is populated during DSI probing and VBT initialization, then consumed by host transfer code, panel power sequencing, mode validation, and DSI sequence execution.

## Dependencies
The header includes DRM CRTC and MIPI DSI definitions plus i915 display types. It forward-declares `struct ref_tracker`.

## Integration points
`intel_dsi.c` implements common helpers, `intel_dsi_vbt.c` parses VBT into the structure and executes sequences, and `intel_dsi_dcs_backlight.c` uses the attached connector and DSI hosts for DCS brightness control.

## Risks
Many fields mirror firmware-provided VBT data; invalid VBT can propagate into lane count, timing, or delay fields. Dual-link mode changes pixel clock interpretation and sequence port selection, so fields must remain consistent with active port masks.

## Test/build signals
Compile coverage validates type availability. Runtime signals include successful MIPI host transfers, correct panel on/off sequencing, stable dual-link operation, and sane debug output from `intel_dsi_log_params()`.
