# Research: sources/linux/drivers/gpu/drm/renesas/rcar-du/rcar_du_encoder.h

## Purpose
`rcar_du_encoder.h` defines the private R-Car DU encoder wrapper and the encoder initialization API used by KMS setup.

## Important APIs/Data Structures
- `struct rcar_du_encoder` embeds `struct drm_encoder` as `base` and records the `enum rcar_du_output` it drives.
- `to_rcar_encoder()` converts a DRM encoder into the private wrapper.
- `rcar_du_encoder_init()` initializes one encoder/bridge/connector pipeline for a DU output and DT node.

## Control Flow
- No executable logic beyond the inline container conversion helper.
- Runtime initialization is implemented in `rcar_du_encoder.c`.

## Dependencies
- Includes `drm/drm_encoder.h`.
- Depends on `enum rcar_du_output` and `struct rcar_du_device` from `rcar_du_drv.h` users.

## Integration Points
- `rcar_du_kms.c` calls `rcar_du_encoder_init()` and later reads `renc->output` to set encoder routing and possible CRTCs.
- `rcar_du_crtc.c` uses `to_rcar_encoder()` in atomic check to compute the CRTC output bitmask.

## Risks
- The private encoder stores only the output enum, so all routing detail must come from `struct rcar_du_device_info`.
- Misusing `to_rcar_encoder()` on non-DU encoders, such as virtual writeback encoders, would be invalid; CRTC code explicitly skips virtual encoders.

## Test/Build Signals
- Build validation comes from encoder, KMS, and CRTC objects sharing the same wrapper definition.
- Runtime validation includes correct output bitmask computation during atomic check.
