# Research: sources/linux/drivers/gpu/drm/renesas/rcar-du/rcar_du_drv.c

## Purpose
`rcar_du_drv.c` is the main R-Car DU DRM platform driver. It defines SoC-specific capabilities, OF match data, DRM driver operations, PM hooks, probe/remove/shutdown flow, and output-name helpers.

## Important APIs/Data Structures
- Many `static const struct rcar_du_device_info` instances describe supported Renesas SoCs: generation, feature flags, quirks, channel masks, output routes, LVDS/VSP counts, DPLL masks, and external clock routing masks.
- `rcar_du_of_table` maps compatible strings to those device-info records.
- `rcar_du_output_name()` formats output enum values for logs.
- `rcar_du_driver` defines DRM driver features, GEM DMA fops, dumb-buffer creation, PRIME import, and driver metadata.
- Platform entry points are `rcar_du_probe()`, `rcar_du_remove()`, and `rcar_du_shutdown()`.

## Control Flow
- Probe allocates a managed DRM device, reads match data, maps MMIO, sets DMA masks, initializes modeset via `rcar_du_modeset_init()`, registers the DRM device, and sets up client/fbdev support.
- Remove and shutdown unregister or shut down DRM mode configuration paths.
- PM suspend/resume delegates to DRM mode config helper suspend/resume.
- Output-name lookup returns stable strings for routing debug and errors.

## Dependencies
- Includes Linux platform, OF, clock, DMA, PM, and MMIO headers plus DRM driver, GEM DMA, fbdev, atomic, and probe helpers.
- Depends on local `rcar_du_drv.h` and `rcar_du_kms.h`.

## Integration Points
- Supplies the `struct rcar_du_device_info` consumed by KMS, group, CRTC, encoder, and plane code.
- Owns the platform device binding and the embedded `struct drm_device`.
- Configures SoC routing constraints later used to set encoder `possible_crtcs` and group routing.

## Risks
- SoC tables are dense and hardware-specific; a wrong route, channel mask, or feature flag changes modeset behavior globally for that compatible string.
- DMA mask or MMIO mapping failures abort probe before KMS setup.
- Probe deferral from encoders, CMM, clocks, or bridges needs to propagate correctly to avoid missing display outputs.

## Test/Build Signals
- Build matrix should cover `CONFIG_DRM_RCAR_DU=y/m` and optional encoder/compositor symbols.
- Runtime signals include successful platform probe for each compatible, valid encoder discovery, DRM device registration, fbdev/client setup, and suspend/resume through DRM helpers.
