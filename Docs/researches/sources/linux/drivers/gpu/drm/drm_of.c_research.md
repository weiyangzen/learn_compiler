# Research: sources/linux/drivers/gpu/drm/drm_of.c

## Purpose

This file provides DRM helpers for parsing Device Tree graph and display properties. It maps OF graph ports to CRTC masks, builds component framework matches, finds attached panels or bridges, derives active encoder endpoints, parses LVDS dual-link and data-mapping properties, counts DSI/(e)DP data lanes, and optionally resolves a parent MIPI DSI bus.

## Important APIs/Data Structures

- CRTC graph helpers include `drm_of_crtc_port_mask()` and `drm_of_find_possible_crtcs()`.
- Component framework helpers include `drm_of_component_match_add()` and `drm_of_component_probe()`.
- Endpoint and sink lookup helpers include `drm_of_encoder_active_endpoint()` and deprecated `drm_of_find_panel_or_bridge()`.
- LVDS helpers include `drm_of_lvds_get_dual_link_pixel_order()`, `drm_of_lvds_get_dual_link_pixel_order_sink()`, and `drm_of_lvds_get_data_mapping()`.
- Lane-count helpers include `drm_of_get_data_lanes_count()` and `drm_of_get_data_lanes_count_ep()`.
- Under `CONFIG_DRM_MIPI_DSI`, `drm_of_get_dsi_bus()` resolves a `struct mipi_dsi_host` from a device's graph connection.
- `enum drm_of_lvds_pixels` records whether a port carries even or odd pixels in dual-link LVDS.

## Control Flow

- `drm_of_crtc_port_mask()` walks registered CRTCs and returns the bit corresponding to the CRTC whose `crtc->port` matches the supplied OF port node.
- `drm_of_find_possible_crtcs()` iterates all endpoints under an encoder port, follows each endpoint to the remote port, ORs together matching CRTC masks, and aborts with zero if a remote port is missing.
- `drm_of_component_probe()` first adds CRTC/interface ports from the master's `ports` phandle list, then scans each available port's endpoints for available remote encoder components, and finally calls `component_master_add_with_match()`.
- `drm_of_encoder_active_endpoint()` walks an encoder node's endpoints, follows each to its remote port, compares against the encoder's current CRTC port, and parses the matching endpoint into `struct of_endpoint`.
- `drm_of_find_panel_or_bridge()` verifies that the graph exists, follows a selected remote endpoint, tries to resolve a panel first, then a bridge if no panel was found.
- LVDS source pixel order reads even/odd pixel markers from remote sink ports for both source ports, validates that exactly one side is even and one side is odd, and returns the corresponding DRM dual-link order. The sink variant reads the markers directly from sink ports.
- `drm_of_lvds_get_data_mapping()` maps known `data-mapping` strings to media bus formats and distinguishes missing from unsupported properties.
- Lane-count helpers count `data-lanes` u32 elements and enforce caller-provided min/max bounds, optionally selecting the endpoint by port and endpoint `reg` values.
- `drm_of_get_dsi_bus()` follows device `port@0` to a remote DSI host node and uses the MIPI DSI host registry to return the host or `-EPROBE_DEFER`.

## Dependencies

- Linux OF graph APIs provide endpoint iteration, phandle parsing, remote endpoint/port/parent lookup, availability checks, and node reference management.
- Linux component framework APIs provide component match construction and master registration.
- DRM bridge, panel, encoder, CRTC, MIPI DSI, and media bus format APIs provide the display objects resolved from Device Tree.
- `CONFIG_DRM_MIPI_DSI` controls availability of DSI bus resolution.

## Integration Points

- Componentized DRM platform drivers can use `drm_of_component_probe()` to bind CRTC/interface components before encoder-side components.
- Encoder drivers use `drm_of_find_possible_crtcs()` to fill `encoder->possible_crtcs` from graph wiring.
- Bridge and panel drivers historically used `drm_of_find_panel_or_bridge()` to locate downstream display elements, though new drivers are directed to `devm_drm_of_get_bridge()`.
- LVDS drivers use the dual-link helpers and `data-mapping` helper to configure pixel ordering and bus formats from DT bindings.
- DSI-controlled devices on sideband buses such as SPI or I2C use `drm_of_get_dsi_bus()` to find the actual DSI host for the video path.

## Risks

- OF node reference ownership is central. Missing `of_node_put()` calls or premature puts can leak nodes or invalidate graph traversal.
- `drm_of_find_possible_crtcs()` returns zero if any endpoint lacks a remote port, which can hide other valid endpoints on the same port.
- Component probing requires the master's `ports` phandle list; missing or unavailable ports cause `-ENODEV` rather than partial binding.
- `drm_of_find_panel_or_bridge()` returns `-EPROBE_DEFER` by default until it proves there is no graph or no remote node, so callers must handle deferred probe correctly.
- LVDS helpers enforce consistent remote pixel markers across all endpoint children of a port, rejecting mixed sink configurations.
- `drm_of_get_dsi_bus()` assumes the device's `port@0` is the DSI input; devices with different graph layouts cannot use it unchanged.

## Test/Build Signals

- Build coverage comes from exported OF helper symbols and the optional `CONFIG_DRM_MIPI_DSI` gated DSI helper.
- DT graph tests should cover missing `ports`, unavailable ports, unavailable remote parents, endpoints without remote ports, and multiple endpoints producing combined CRTC masks.
- Panel/bridge lookup tests should cover absent graph, absent remote node, panel success, bridge fallback, and deferred probe behavior.
- LVDS tests should cover even/odd valid pairs, missing markers, both ports marked the same, disconnected ports, and unsupported `data-mapping` strings.
- Lane-count tests should verify missing properties, below-minimum counts, above-maximum counts, and endpoint lookup by registers.
