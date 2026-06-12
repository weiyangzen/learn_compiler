# Research: sources/linux/drivers/gpu/drm/i915/display/intel_dp_hdcp.h

## Purpose
This header exposes DisplayPort HDCP initialization for i915 digital ports and connectors. It keeps the DP-specific HDCP shim implementation private to `intel_dp_hdcp.c`.

## Important APIs and Data Structures
The only declared function is `intel_dp_hdcp_init(struct intel_digital_port *dig_port, struct intel_connector *intel_connector)`. The header forward-declares `struct intel_connector` and `struct intel_digital_port`.

## Control Flow
DP connector setup calls this function after the digital port and connector are associated. The implementation decides whether to install HDCP support based on port support, MST state, and whether the link is eDP.

## Dependencies
The header has no external includes. It relies on callers already knowing the i915 digital port and connector types.

## Integration Points
This declaration is used by DP and MST connector creation paths. For MST, dynamically created connectors call it so each stream connector can participate in HDCP through the MST shim.

## Risks
Initialization must happen after connector MST fields are valid because the implementation chooses the SST or MST shim based on `intel_connector->mst.dp`. It also intentionally skips eDP, so changes to eDP HDCP policy would need an implementation update, not just a caller-side change.

## Test and Build Signals
Build signals are prototype consistency with `intel_dp_hdcp.c`. Runtime signals are whether external DP and MST connectors expose and execute HDCP properties while eDP connectors remain unaffected.
