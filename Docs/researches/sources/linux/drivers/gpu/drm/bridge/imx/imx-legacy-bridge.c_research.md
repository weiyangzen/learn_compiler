# Research: sources/linux/drivers/gpu/drm/bridge/imx/imx-legacy-bridge.c

## Purpose

This file provides a small DRM bridge for legacy i.MX device tree bindings that describe display modes through `display-timings` instead of a proper panel driver.

## Important APIs/Data Structures

- `struct imx_legacy_bridge` embeds `struct drm_bridge`, a fixed `drm_display_mode`, and bus flags.
- `imx_legacy_bridge_funcs` implements no-connector attach and `get_modes`.
- `devm_imx_drm_legacy_bridge()` is the exported factory that reads a display mode and registers the managed bridge.

## Control Flow

- Callers pass a device, device node, and connector type to `devm_imx_drm_legacy_bridge()`.
- The factory allocates the bridge, reads the native display mode and bus flags with `of_get_drm_display_mode()`, marks the mode as driver-provided, sets bridge OF node, ops, and connector type, then adds the bridge with devm cleanup.
- Attach succeeds only with `DRM_BRIDGE_ATTACH_NO_CONNECTOR`.
- `get_modes` exposes the fixed mode to the connector and copies the stored bus flags into display info.

## Dependencies

- DRM bridge, modes, and probe helper APIs.
- `drm/bridge/imx.h` for the exported constructor declaration.
- Video OF display timing/videomode helpers.
- Linux export infrastructure.

## Integration Points

- Used by legacy i.MX DRM IPUv3 paths that still consume display-timings nodes.
- Bridge ops advertise `DRM_BRIDGE_OP_MODES`, allowing connector mode enumeration through the bridge.
- Newer designs are expected to use panel drivers instead.

## Risks

- The bridge is intentionally fixed-mode; it does not handle EDID, HPD, or dynamic connector state.
- It rejects connector creation, so callers must integrate it into a no-connector bridge chain.
- Bus flags come directly from the legacy timing node, so incorrect DT polarity data propagates to the pipeline.

## Test/Build Signals

- Build coverage requires `CONFIG_DRM_IMX_LEGACY_BRIDGE`.
- Runtime tests should confirm a display-timings node produces one fixed driver mode and expected bus flags.
- Legacy users should verify the bridge type passed by the caller matches the physical output.
