# Research: sources/linux/drivers/gpu/drm/bridge/cadence/cdns-dsi-j721e.h

## Purpose

This header declares the TI J721E Cadence DSI wrapper operations for the Cadence DSI core.

## Important APIs/Data Structures

- It includes `cdns-dsi-core.h` so the platform operations type is visible.
- It declares `extern const struct cdns_dsi_platform_ops dsi_ti_j721e_ops`.
- The include guard prevents duplicate declarations.

## Control Flow

- `cdns-dsi-core.c` includes this header when J721E support is enabled.
- The OF match table stores `&dsi_ti_j721e_ops` as match data for `ti,j721e-dsi`.
- At runtime, the core invokes the callback table during probe, pre-enable, and post-disable.

## Dependencies

- Depends on the core DSI header for `struct cdns_dsi_platform_ops`.
- Depends on the matching implementation in `cdns-dsi-j721e.c`.

## Integration Points

- Provides the compile-time contract between the optional J721E wrapper file and the generic Cadence DSI core.
- Used only when the core driver is built with J721E support.

## Risks

- If the declaration and implementation diverge, optional J721E builds fail at compile or link time.
- The header intentionally exposes only the callback table, so any additional wrapper state must remain in the shared `struct cdns_dsi`.

## Test/Build Signals

- A build with `CONFIG_DRM_CDNS_DSI_J721E=y/m` validates the exported symbol declaration.
- A non-J721E build should not require this header path outside conditional core code.
