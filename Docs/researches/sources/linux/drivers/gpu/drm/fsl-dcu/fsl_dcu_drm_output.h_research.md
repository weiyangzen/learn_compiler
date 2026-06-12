# Research: sources/linux/drivers/gpu/drm/fsl-dcu/fsl_dcu_drm_output.h

## Purpose
This header defines the fsl-dcu connector wrapper and declares encoder/output creation APIs used by the KMS setup path.

## Important APIs/Data Structures
`struct fsl_dcu_drm_connector` embeds `struct drm_connector` and stores the associated encoder and optional panel. `to_fsl_dcu_connector()` converts a DRM connector pointer back to the wrapper. The exported declarations are `fsl_dcu_drm_encoder_create()` and `fsl_dcu_create_outputs()`.

## Control Flow
No executable flow is present except the inline container conversion helper, which returns `NULL` for a `NULL` connector.

## Dependencies
The structure relies on DRM connector, encoder, and panel types supplied by files including this header. It is included by the driver-private header, making its declarations visible across the fsl-dcu driver.

## Integration Points
The RGB/output implementation fills this connector during panel attachment. KMS initialization calls the declared functions after CRTC creation. The main private device embeds one instance of this connector as `fsl_dev->connector`.

## Risks
Only one connector object is embedded in the private state, so this design assumes one output path per DCU device. Any future multi-output support would need a different ownership model. The header does not itself include all DRM type definitions, so include order remains important.

## Test/Build Signals
Compile signal is successful inclusion from `fsl_dcu_drm_drv.h` and output implementation files. Runtime signal is correct connector creation, panel mode enumeration, and encoder attachment.
