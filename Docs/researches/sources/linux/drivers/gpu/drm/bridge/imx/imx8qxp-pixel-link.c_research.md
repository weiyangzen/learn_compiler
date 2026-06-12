# Research: sources/linux/drivers/gpu/drm/bridge/imx/imx8qxp-pixel-link.c

## Purpose

This file implements the i.MX8QM/QXP display pixel-link DRM bridge. It controls SCU firmware miscellaneous controls for a DC stream's pixel-link master address, master enable, valid, and sync signals, and selects the downstream bridge from the active DT graph output port.

## Important APIs/Data Structures

- `struct imx8qxp_pixel_link` contains the DRM bridge, device, SCU IPC handle, DC ID, stream ID, sink SCU resource, selected master address, and the SCU control IDs used for address, enable, valid, and sync.
- `imx8qxp_pixel_link_bridge_funcs` supplies attach, mode set, atomic enable/disable, and bus-format negotiation.
- `imx8qxp_pixel_link_enable_*()` and `imx8qxp_pixel_link_disable_*()` wrap `imx_sc_misc_set_control()` for the three runtime control lines.
- Supported input and output formats are pass-through `MEDIA_BUS_FMT_RGB888_1X36_CPADLO` and `MEDIA_BUS_FMT_RGB666_1X36_CPADLO`.

## Control Flow

- Probe allocates a managed bridge, obtains the SCU IPC handle, reads `fsl,dc-id` and `fsl,dc-stream-id`, maps the stream to DC0 or DC1 SCU resource and to MST1 or MST2 control IDs, disables all pixel-link controls to the power-on default, finds the next bridge, then registers the DRM bridge.
- `imx8qxp_pixel_link_find_next_bridge()` scans output ports 1 through 4, picks the first available output port, walks up to two endpoint remotes, selects the first bridge by default, but replaces it with a remote marked `fsl,companion-pxl2dpi` when present.
- `mode_set` writes the selected master address derived from the output port.
- `atomic_enable` enables master, valid, and sync controls through SCU; `atomic_disable` disables the same controls.
- `attach` requires `DRM_BRIDGE_ATTACH_NO_CONNECTOR` and attaches the selected downstream bridge.

## Dependencies

- Uses the i.MX SCU firmware IPC API and `dt-bindings/firmware/imx/rsrc.h` resource/control IDs.
- Uses DRM bridge, atomic state helper, media bus formats, OF graph helpers, and platform-driver registration.
- Depends on downstream bridge availability through `of_drm_find_and_get_bridge()`.

## Integration Points

- DT properties `fsl,dc-id` and `fsl,dc-stream-id` define which DC stream the bridge controls.
- Output port ID determines `mst_addr`; port 1 maps to master address 0, through port 4 mapping to address 3.
- The downstream bridge can be a PXL2DPI instance or another bridge selected through the graph, with explicit preference for a companion PXL2DPI endpoint when dual-link wiring needs it.
- The bridge is a pass-through bus-format participant in the i.MX display bridge chain.

## Risks

- SCU calls are logged on failure but enable/disable helpers do not propagate errors to DRM atomic callers.
- Only two remote endpoints per selected output port are considered, so unusual graph topologies will be ignored.
- The first available output port wins, which makes DT availability flags part of the runtime routing policy.
- If no downstream bridge has probed yet, probe defers; if remote parents are disabled, endpoints are skipped.

## Test/Build Signals

- Build signal is successful platform-driver registration for `fsl,imx8qm-dc-pixel-link` and `fsl,imx8qxp-dc-pixel-link`.
- Probe success requires SCU IPC availability, valid DC properties, a usable output port, and downstream bridge discovery.
- Runtime signal is SCU control programming during mode set and atomic enable, plus correct MST routing for each active output port.
- Format negotiation should show unchanged 36-bit RGB888 or RGB666 media bus formats across the bridge.
