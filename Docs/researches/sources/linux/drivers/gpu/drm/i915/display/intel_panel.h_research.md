# Research: sources/linux/drivers/gpu/drm/i915/display/intel_panel.h

## Purpose
This header declares the fixed-panel, mode-selection, registration, and prepare/unprepare interfaces for Intel display connectors.

## Important APIs/Data Structures
It forward declares DRM connector, connector state, display mode, EDID, and Intel connector/CRTC/display/encoder structures. Declarations cover panel init/fini/register/unregister, detection, SSC policy, fixed mode lookup, downclock/highest mode selection, get_modes, DRRS type, mode validation, config compute, fixed-mode import, and panel prepare/unprepare.

## Control Flow
No executable flow exists. The header defines the callable surface that connector and encoder implementations use during probing, atomic checks, and power sequencing.

## Dependencies
It includes Linux types and relies on external declarations for `enum drm_connector_status`, `enum drm_mode_status`, `enum drrs_type`, and `enum intel_output_format`.

## Integration Points
The functions are used by LVDS/eDP/DSI/SDVO panel paths, backlight initialization, VRR/DRRS logic, pfit computation, and display power sequencing.

## Risks
Callers must respect ownership of returned mode pointers: fixed modes remain on the panel list unless duplicated for probing. `intel_panel_prepare()` and `intel_panel_unprepare()` assume connector state corresponds to a panel-backed connector.

## Test/Build Signals
Build coverage should include all connector implementations that call these prototypes. Runtime verification belongs to `intel_panel.c`.
