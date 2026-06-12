# Research: sources/linux/drivers/gpu/drm/tidss/tidss_crtc.h

## Purpose
This header declares the TIDSS CRTC wrapper, extended CRTC state, conversion macros, IRQ hooks, and CRTC creation entry point used by the TI Keystone Display SubSystem driver.

## Important APIs/data structures
- `to_tidss_crtc(c)` converts a `struct drm_crtc *` to `struct tidss_crtc *`.
- `struct tidss_crtc` embeds `struct drm_crtc`, stores the hardware videoport id, tracks a pending `drm_pending_vblank_event`, and owns a framedone completion.
- `to_tidss_crtc_state(x)` converts base CRTC state to `struct tidss_crtc_state *`.
- `struct tidss_crtc_state` embeds `struct drm_crtc_state` first and adds `plane_pos_changed`, `bus_format`, and `bus_flags`.
- Public functions are `tidss_crtc_vblank_irq()`, `tidss_crtc_framedone_irq()`, `tidss_crtc_error_irq()`, and `tidss_crtc_create()`.

## Control flow
The header has no executable flow, but it defines the objects used by `tidss_crtc.c`: IRQ handlers update vblank/page-flip/framedone state, and `tidss_crtc_create()` allocates/registers a CRTC for a hardware videoport.

## Dependencies
It includes Linux completion/wait primitives and DRM CRTC definitions. It forward-declares `struct tidss_device` so users do not need the full driver-device definition to reference CRTC APIs.

## Integration points
Other TIDSS modules include this header to create CRTCs during KMS initialization and to route DISPC IRQs to the correct DRM CRTC. Plane and atomic code use the extended state fields to trigger layer repositioning and carry bus format/flag decisions.

## Risks
`struct tidss_crtc_state` requires the base state to remain the first field for `container_of` conversions. Any new state fields must be copied in duplicate-state paths and destroyed/reset consistently in `tidss_crtc.c`.

## Test/build signals
Build success of TIDSS objects signals that the declarations match their definitions. Runtime signals are indirect: vblank IRQs, framedone completions, sync-lost logging, and successful CRTC creation/modeset paths.
