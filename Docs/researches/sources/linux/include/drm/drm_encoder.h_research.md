# Research: sources/linux/include/drm/drm_encoder.h

## Purpose
`drm_encoder.h` defines the DRM encoder object and callbacks. Encoders sit between CRTCs and connectors and describe which CRTCs can drive which output signal blocks.

## Important APIs/Data Structures
`struct drm_encoder_funcs` provides reset, destroy, late/early register, and debugfs init hooks. `struct drm_encoder` stores parent device, mode object base, name, encoder type, stable index, `possible_crtcs`, `possible_clones`, current legacy CRTC, bridge chain, function tables, and debugfs directory. Helpers include `drm_encoder_init()`, `drmm_encoder_init()`, `drmm_encoder_alloc()`, `drmm_plain_encoder_alloc()`, `drm_encoder_index()`, `drm_encoder_mask()`, `drm_encoder_crtc_ok()`, `drm_encoder_find()`, `drm_encoder_cleanup()`, and encoder iterators.

## Control Flow
Drivers allocate or initialize encoders before device registration, set possible CRTC and clone masks, attach bridge chains as needed, and expose the encoder through mode config object lists. Legacy modeset code may read `encoder->crtc`; atomic drivers use connector state instead.

## Dependencies
The header includes list, ctype, `drm_crtc.h`, `drm_mode.h`, `drm_mode_object.h`, and `drm_util.h`. It depends on CRTC masks from `drm_crtc.h` and KMS object lookup.

## Integration Points
Encoders integrate CRTC routing, connector attachment, bridge chains, mode object lookup, debugfs, and late/early device registration. `possible_crtcs` is interpreted through stable CRTC indices.

## Risks
Incorrect `possible_crtcs` or `possible_clones` masks lead to invalid routing decisions or warnings. `destroy` must be NULL when using managed allocation. Atomic drivers should not rely on the legacy `crtc` pointer for current routing.

## Test/Build Signals
Tests should cover encoder registration, mode object lookup, routing masks, clone configuration, bridge integration, and unregister cleanup. Build catches callback signature and include-order issues.
