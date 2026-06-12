# Research: sources/linux/drivers/gpu/drm/nouveau/nouveau_backlight.c

## Purpose
This implementation registers and tears down Nouveau backlight devices for internal LVDS/eDP panels. It supports NV40 register-backed brightness, NV50+ output brightness callbacks, and eDP DPCD AUX brightness when the panel advertises suitable capabilities.

## Important APIs/Data Structures
- Data structures: `ida`, `nouveau_backlight`, `backlight_device`, `nouveau_encoder`, `nouveau_drm`, `nvif_object`, `backlight_ops`, `backlight_properties`, `drm_connector`, `drm_device`, `drm_crtc`, `drm_modeset_acquire_ctx`, `nouveau_connector`, `drm_dp_aux`, `nvif_device`.
- Functions/prototypes: `nouveau_get_backlight_name`, `nv40_get_intensity`, `nv40_set_intensity`, `nv40_backlight_init`, `nv50_edp_get_brightness`, `nv50_edp_set_brightness`, `nv50_get_intensity`, `nv50_set_intensity`, `nv50_backlight_init`, `nouveau_backlight_init`, `nouveau_backlight_fini`, `nouveau_backlight_ctor`, `nouveau_backlight_dtor`.
- Macros/constants: `BL_NAME_SIZE`.

## Control Flow
Initialization skips Apple GMUX, selects an LVDS or eDP encoder, allocates `nouveau_backlight`, chooses NV40 or NV50+ setup based on GPU family, optionally initializes eDP DPCD backlight state, checks ACPI native-backlight policy, allocates a stable `nv_backlight` name with `ida`, registers a Linux backlight device, seeds brightness if needed, and updates status. eDP get/set callbacks take DRM modeset locks with deadlock backoff before reading active CRTC state or sending AUX brightness writes. Failure paths free the object and may register ACPI video backlight instead.

## Dependencies
- Includes: `<linux/apple-gmux.h>`, `<linux/backlight.h>`, `<linux/idr.h>`, `<drm/drm_probe_helper.h>`, `"nouveau_drv.h"`, `"nouveau_reg.h"`, `"nouveau_encoder.h"`, `"nouveau_connector.h"`, `"nouveau_acpi.h"`.
- Type dependencies: Nouveau DRM client, connector, channel, and GEM state.

## Integration Points
The file integrates DRM connector/encoder state, Nouveau encoder output methods, NVIF register access, DRM DP AUX/eDP backlight helpers, the Linux backlight subsystem, Apple GMUX detection, and ACPI backlight policy wrappers from `nouveau_acpi.h`.

## Risks
Panel brightness paths are hardware- and firmware-sensitive. Important risks are registering duplicate backlight devices against ACPI, incorrect modeset locking for eDP AUX access, failing to release `ida` IDs, assuming unconfirmed Ampere behavior, and fallback behavior that hides a real Nouveau backlight failure behind ACPI registration.

## Test/Build Signals
Build signals include references to Linux backlight, DRM DP helper, and Nouveau connector/encoder APIs. Runtime signals are successful `nv_backlight` registration, brightness read/write on NV40 and NV50+ panels, DPCD backlight enablement logs, and clean `nouveau_backlight_fini()` removal.
