# Research: sources/linux/drivers/gpu/drm/renesas/rz-du/rzg2l_du_kms.h

## Purpose
This header declares RZ/G2L DU KMS helpers and the driver-specific pixel format metadata.

## Important APIs and Data Structures
`struct rzg2l_du_format_info` maps a DRM fourcc to a V4L2 format, plane count, and horizontal chroma subsampling. Declared functions include `rzg2l_du_format_info()`, `rzg2l_du_modeset_init()`, `rzg2l_du_dumb_create()`, and a GEM prime import declaration.

## Control Flow
No executable flow exists apart from consumers calling the declared APIs.

## Dependencies
It depends on Linux fixed-width types and forward declarations for DRM and DMA objects. The concrete implementation pulls in DRM and V4L2 details.

## Integration Points
VSP plane setup uses format metadata to configure VSP1. Driver probe calls modeset init and DRM dumb-create hooks call the dumb-buffer helper.

## Risks
The GEM prime import declaration is not implemented in the listed RZ/G2L source files, so it may be provided elsewhere or be stale. Format metadata must remain synchronized with VSP-supported format arrays.

## Test and Build Signals
Compile coverage comes from KMS, VSP, and driver objects. Runtime signal is correct format lookup for framebuffer creation and VSP plane updates.
