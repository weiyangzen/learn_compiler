# Research: sources/linux/drivers/gpu/drm/renesas/rz-du/rzg2l_du_drv.c

## Purpose
This file is the platform DRM driver for the RZ/G2L Display Unit. It declares SoC routing data, DRM driver operations, probe/remove/shutdown handling, DMA mask setup, and DRM device registration.

## Important APIs and Data Structures
Important static data includes `rzg2l_du_r9a07g043u_info`, `rzg2l_du_r9a07g044_info`, and `rzg2l_du_r9a09g057_info`, each describing available channels and output routes. The DRM driver uses DMA GEM helpers and exposes dumb-buffer creation through `rzg2l_du_dumb_create()`. The public helper `rzg2l_du_output_name()` maps output enum values to strings.

## Control Flow
Probe rejects firmware-only DRM, allocates `struct rzg2l_du_device`, records OF match data, maps DU MMIO, coerces a 32-bit DMA mask, initializes KMS, registers the DRM device, logs probe, and starts DRM clients. Remove unregisters and shuts down DRM, then finalizes polling. Shutdown performs atomic helper shutdown.

## Dependencies
It depends on platform/OF APIs, DRM core, DRM client setup, DMA GEM/fbdev helpers, and local KMS initialization. Compatible strings bind the driver to RZ/G2L-like DU instances.

## Integration Points
KMS initialization consumes the SoC route table for encoder discovery and CRTC assignment. The platform driver owns the lifecycle of all DU KMS objects and the shared MMIO base.

## Risks
Bad or missing OF match data would leave route information absent. DMA is limited to 32-bit coherent masks. Probe error paths rely on KMS cleanup through polling finalization and managed DRM resources.

## Test and Build Signals
Signals include successful platform probe for the three compatible strings, DRM device registration, fbdev/client creation, and mode-setting cleanup on remove or shutdown.
