# Research: sources/linux/drivers/gpu/drm/exynos/exynos_drm_crtc.h

## Purpose
This header exposes the Exynos CRTC helper API shared by display controllers, encoders, and bridge glue. It is the public local interface for creating CRTCs, locating them by output type, mapping encoders, handling tearing-effect signals, and arming pending events.

## Important APIs/data structures
- `exynos_drm_crtc_create()` creates a DRM CRTC backed by `struct exynos_drm_crtc`.
- `exynos_drm_crtc_get_by_type()` returns the CRTC for a requested `EXYNOS_DISPLAY_TYPE_*`.
- `exynos_drm_set_possible_crtcs()` derives `encoder->possible_crtcs`.
- `exynos_drm_crtc_te_handler()` forwards TE synchronization to the active CRTC implementation.
- `exynos_crtc_handle_event()` handles pending vblank event arming for page flips.

## Control flow
The header itself has no executable control flow. It defines the call contract used by display engines during bind, by encoders/bridges during attachment, and by interrupt handlers during TE or vblank handling.

## Dependencies
It includes `exynos_drm_drv.h`, which defines `struct exynos_drm_crtc`, output type enums, and callback ops. It relies on DRM core forward declarations included through the driver header.

## Integration points
FIMD uses the creation and event APIs. DSI uses TE forwarding and CRTC lookup. DPI and MIC use CRTC lookup or encoder routing indirectly through these declarations. The main driver relies on component bind ordering so CRTC-producing drivers are available before connector/bridge users call the lookup functions.

## Risks
Because this is a local header, ABI risk is internal to the Exynos DRM module. The key risk is signature drift: controller drivers and bridge drivers must agree on the callback and output-type contract in `exynos_drm_drv.h`.

## Test/build signals
Compile success of every Exynos display component is the primary signal. Runtime signals are correct encoder-to-CRTC masks and TE/page-flip behavior when DSI command mode is active.
