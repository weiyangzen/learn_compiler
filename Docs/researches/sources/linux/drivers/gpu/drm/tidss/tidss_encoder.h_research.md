# Research: sources/linux/drivers/gpu/drm/tidss/tidss_encoder.h

## Purpose
Declares the TIDSS encoder creation API used by KMS setup.

## Important APIs/Data Structures
The only public function is `tidss_encoder_create(struct tidss_device *tidss, struct drm_bridge *next_bridge, u32 encoder_type, u32 possible_crtcs)`.

## Control Flow
No runtime flow exists in this header. `tidss_kms.c` calls the function after creating a CRTC for a detected panel or bridge.

## Dependencies
Includes DRM encoder definitions and forward-declares `struct tidss_device`. The implementation also requires bridge objects supplied by KMS.

## Integration Points
Connects KMS pipe discovery to encoder/bridge/connector construction in `tidss_encoder.c`.

## Risks
The API assumes the caller already selected a valid downstream bridge, encoder type, and CRTC mask. Mismatched arguments surface during attach or atomic checks.

## Test/Build Signals
Build catches signature drift. Runtime signals are successful modeset initialization and connector creation.
