# Research: sources/linux/drivers/gpu/drm/renesas/rcar-du/rcar_du_encoder.c

## Purpose
`rcar_du_encoder.c` creates DRM encoders and bridge connectors for R-Car DU output pipelines described in device tree. It supports direct panels on DPAD outputs and bridge-based LVDS/DSI/HDMI-style chains.

## Important APIs/Data Structures
- `rcar_du_encoder_count_ports()` counts `port` children under an encoder/panel DT node.
- `rcar_du_encoder_init()` is the public initializer for one DU output and connected endpoint.
- `rcar_du_encoder_funcs` is currently an empty DRM encoder function table.
- Uses `struct rcar_du_encoder` from `rcar_du_encoder.h` and stores bridge pointers into `rcdu->lvds[]` or `rcdu->dsi[]` for internal encoders.

## Control Flow
- For DPAD outputs with a single DT port, the code treats the remote node as a panel and creates a DPI panel bridge.
- Otherwise it resolves a DRM bridge from the remote node and records LVDS/DSI bridges when applicable.
- On Gen3+, it skips LVDS1 when used as a dual-link companion and skips disconnected LVDS outputs with `-ENOLINK`.
- It allocates a managed DRM encoder, stores the output enum, attaches the bridge chain without creating a connector, creates a bridge connector, and attaches it to the encoder.

## Dependencies
- Includes OF helpers and DRM bridge/panel/connector headers.
- Depends on `rcar_du_drv.h`, `rcar_du_encoder.h`, and `rcar_lvds.h`.
- Uses bridge discovery APIs `of_drm_find_bridge()`, `of_drm_find_panel()`, `devm_drm_panel_bridge_add_typed()`, and `drm_bridge_connector_init()`.

## Integration Points
- Called by `rcar_du_kms.c` while iterating DT graph endpoints.
- Provides output metadata later consumed by CRTC atomic check and KMS encoder `possible_crtcs` setup.
- Supplies LVDS/DSI bridge pointers for CRTC pixel-clock enable/disable hooks.

## Risks
- Probe ordering depends on external bridge/panel drivers and may return `-EPROBE_DEFER`.
- The DPAD single-port heuristic must match DT binding expectations.
- Skipped LVDS outputs are non-fatal by design, so missing outputs require careful DT and log inspection.

## Test/Build Signals
- Build with DPAD, LVDS, DSI, and bridge connector support validates symbols.
- Runtime validation includes DT graph enumeration, connector creation, bridge attach success, and modeset through panel and bridge chains.
