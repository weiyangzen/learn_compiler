# Research: sources/linux/drivers/gpu/drm/nouveau/nouveau_connector.h

## Purpose
Defines Nouveau connector state, connector atomic property state, backlight wrapper, helper predicates, and connector-related public APIs.

## Important APIs/Data Structures
`struct nouveau_conn_atom` embeds `drm_connector_state` and stores dithering, scaler/underscan, procamp values, and a set-mask. `struct nouveau_connector` embeds `drm_connector`, DCB type/index, nvif connector/events, DP AUX, fixed DP encoder, detected encoder, EDID/native mode, optional backlight, and pre-atomic property state. Helpers include `nouveau_connector`, `nouveau_connector_is_mst`, `nouveau_for_each_non_mst_connector_iter`, and `nouveau_crtc_connector_get`.

## Control Flow
The header exposes creation, HPD, property attach/reset/duplicate/destroy/get/set, native-mode lookup, clock validation, and backlight lifecycle hooks. When backlight support is disabled, hooks become no-ops.

## Dependencies
Includes nvif connector/event, DRM DP/CRTC/encoder/util headers, hardware class macros for property values, and Nouveau CRTC/encoder headers.

## Integration Points
Used by connector implementation, display hotplug iteration, DP detection/IRQ code, encoder paths, and CRTC helpers that need the active connector.

## Risks
The atomic property enum values intentionally match NV50/GF119 hardware fields, so changing them breaks display programming. MST connectors are filtered out by the iterator macro, so callers must use the correct iterator for root versus MST connectors.

## Test/Build Signals
Compile with and without `CONFIG_DRM_NOUVEAU_BACKLIGHT`. Runtime coverage should include atomic and non-atomic modeset paths, MST root connector filtering, and connector property duplication/reset.
