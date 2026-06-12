# Research: sources/linux/drivers/gpu/drm/exynos/exynos_drm_dpi.c

## Purpose
This file implements Exynos parallel DPI/RGB output support. It creates a DRM encoder and connector for a directly attached panel or fixed display timings described in device tree.

## Important APIs/data structures
- `struct exynos_dpi` stores the encoder, connector, device, optional panel, panel node, and optional fixed `videomode`.
- `exynos_dpi_probe()` parses device tree and returns the embedded encoder to the caller.
- `exynos_dpi_bind()` initializes the encoder, sets possible CRTCs to the LCD CRTC, and creates the connector.
- `exynos_dpi_remove()` disables the panel path.
- Connector helpers implement detect and mode enumeration; encoder helpers prepare/enable and disable/unprepare the panel.

## Control flow
Probe allocates context, parses graph port `FIMD_PORT_RGB`, and accepts either fixed `display-timings` or a remote panel node. Bind initializes a simple TMDS encoder, attaches helper callbacks, maps it to the LCD CRTC, and creates a DPI connector. During mode probing, fixed FIMD timings take precedence over panel-provided modes. Enable prepares then enables the panel; disable performs the reverse order.

## Dependencies
The file uses OF graph parsing, panel lookup, DRM connector/encoder helpers, simple KMS helpers, and video mode conversion. It depends on `exynos_drm_crtc.h` for encoder-to-CRTC routing.

## Integration points
FIMD probe calls `exynos_dpi_probe()` and stores the returned encoder. FIMD bind calls `exynos_dpi_bind()` if a DPI encoder exists. The connector appears in the master DRM mode config after component bind.

## Risks
`exynos_dpi_probe()` returns `NULL` when no DPI endpoint or timings exist, which callers must treat as absence rather than fatal failure. Panel lookup can defer via an error pointer. The connector always reports connected, so bad device-tree graph or panel power sequencing issues may surface later as failed modesets rather than hotplug status changes.

## Test/build signals
Build coverage requires `CONFIG_DRM_EXYNOS_DPI`. Runtime signals include connector creation as `DRM_MODE_CONNECTOR_DPI`, modes from fixed timings or panel, and successful panel prepare/enable on CRTC enable.
