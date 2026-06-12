# Research: sources/linux/drivers/gpu/drm/renesas/rz-du/rzg2l_du_encoder.h

## Purpose
This header defines the RZ/G2L DU encoder wrapper and declares encoder initialization.

## Important APIs and Data Structures
`struct rzg2l_du_encoder` embeds `struct drm_encoder` and records the `enum rzg2l_du_output`. `to_rzg2l_encoder()` converts DRM encoders to the private type. `rzg2l_du_encoder_init()` creates and attaches an encoder for an output and DT entity.

## Control Flow
Only inline container conversion occurs here. Runtime bridge and connector setup is in the C file.

## Dependencies
It depends on DRM encoder declarations and Linux `container_of`. The output enum comes from the driver header included by implementation users.

## Integration Points
KMS initialization uses this header to create encoders and later inspect their output route for possible CRTC/cloning masks.

## Risks
The wrapper stores only the output enum. Any future encoder-specific state, such as clock or bus-format policy, would require extending this struct and updating allocation paths.

## Test and Build Signals
Compile coverage is provided by KMS and encoder files. Runtime signal is correct route assignment through `renc->output`.
