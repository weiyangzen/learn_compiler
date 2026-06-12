# Research: sources/linux/include/drm/drm_of.h

## Purpose
`drm_of.h` declares DRM helpers for Open Firmware/device tree display graphs. It maps OF ports to CRTCs, builds component matches, finds active endpoints, locates panels or bridges, parses LVDS and data-lane properties, obtains DSI hosts, and removes panel bridges.

## Important APIs/Data Structures
- `enum drm_lvds_dual_link_pixels` describes even/odd versus odd/even pixel ordering for dual-link LVDS.
- OF-enabled APIs include `drm_of_crtc_port_mask()`, `drm_of_find_possible_crtcs()`, `drm_of_component_match_add()`, `drm_of_component_probe()`, `drm_of_encoder_active_endpoint()`, `drm_of_find_panel_or_bridge()`, LVDS pixel/data mapping helpers, and data-lane count helpers.
- `drm_of_get_dsi_bus()` is available when both OF and DRM MIPI DSI are enabled; otherwise it returns `ERR_PTR(-EINVAL)`.
- `drm_of_panel_bridge_remove()` conditionally removes a panel bridge by following a remote graph endpoint.
- Inline helpers return the active endpoint ID or port ID from `drm_of_encoder_active_endpoint()`.

## Control Flow
Drivers use OF graph nodes during probe to discover display pipelines. Component helpers assemble subdevices, CRTC helpers translate graph ports into possible CRTC masks, and panel/bridge helpers locate downstream display components. For panel bridge removal, the helper finds the remote node, gets the bridge, removes the panel bridge, drops references, and returns a status. When OF or bridge support is disabled, many helpers compile to `-EINVAL`, zero, or no-op stubs.

## Dependencies
The header includes Linux error and OF graph APIs. It conditionally includes `linux/of.h` and `drm_bridge.h` when OF and panel bridge support are enabled. It forward-declares component, device, DRM device/encoder/panel/bridge, device node, and MIPI DSI types.

## Integration Points
It integrates DRM drivers with device-tree graph bindings, component framework probing, panel and bridge discovery, LVDS dual-link binding data, MIPI DSI host lookup, and DRM bridge reference management.

## Risks
Configuration guards materially change behavior: disabled `CONFIG_OF`, `CONFIG_DRM_MIPI_DSI`, or `CONFIG_DRM_PANEL_BRIDGE` produces stubs that fail with `-EINVAL` or return zero. Drivers must handle missing remote nodes and ERR_PTR returns. Reference management around OF nodes and bridges must be balanced, as shown by `drm_of_panel_bridge_remove()`.

## Test/Build Signals
Build should be checked with OF enabled and disabled, with and without DSI and panel bridge support. Tests should cover graph endpoint lookup, CRTC mask derivation, component match/probe setup, panel-or-bridge discovery, LVDS pixel order/data mapping parsing, lane count bounds, DSI host lookup failures, and panel bridge removal reference cleanup.
