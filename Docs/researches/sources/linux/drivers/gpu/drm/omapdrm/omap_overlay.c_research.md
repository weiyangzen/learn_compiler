# Research: sources/linux/drivers/gpu/drm/omapdrm/omap_overlay.c

## Purpose
Manages hardware overlay allocation for OMAP DRM atomic plane updates. It models DISPC hardware overlays, assigns free overlays to DRM planes based on capabilities and pixel format, releases them in atomic state, and disables unused hardware overlays after commits.

## Important APIs/data structures
- `overlay_id_to_name[]` maps OMAP DSS plane IDs to stable names.
- `struct omap_hw_overlay` is allocated per DISPC overlay and stores index, name, hardware ID, and capabilities.
- Public APIs: `omap_hwoverlays_init()`, `omap_hwoverlays_destroy()`, `omap_overlay_assign()`, `omap_overlay_release()`, and `omap_overlay_update_state()`.
- Uses `struct omap_global_state` and its `hwoverlay_to_plane` map as the atomic transaction's overlay ownership table.

## Control flow
- Initialization queries the number of DISPC overlays, reads capabilities for the known hardware plane IDs, allocates overlay descriptors, assigns indices, and stores them in `priv->overlays`.
- Assignment searches the atomic overlay map for an unused overlay whose caps cover the requested caps and whose DISPC color mode supports the requested FourCC. Dual-overlay requests repeat the search after reserving the first overlay.
- Release clears an overlay entry from the atomic map when a plane no longer needs it or must be reallocated.
- After atomic update/disable, `omap_overlay_update_state()` checks the committed global state and disables a hardware overlay through DISPC when no plane owns it.
- Destruction frees all descriptors and resets `priv->num_ovls`.

## Dependencies
Uses DRM atomic helpers, DRM print helpers, OMAP driver state, and DISPC overlay capability/color-mode/enable functions. It includes the TILER header indirectly for OMAP DRM display types.

## Integration points
`omap_plane.c` calls assignment and release during atomic checks and calls update-state during atomic update/disable. Driver probe/init calls `omap_hwoverlays_init()` after DISPC is available and teardown calls destroy.

## Risks
Assignment returns `-ENOMEM` for no suitable overlay, conflating allocation pressure with hardware resource exhaustion. Dual-overlay allocation must roll back the first reservation on second reservation failure; this file handles that but relies on atomic callers preserving the map. The static hardware ID array assumes the DISPC overlay order and maximum count fit the listed IDs.

## Test/build signals
Build requires OMAP DRM DISPC overlay APIs. Runtime signals include successful atomic plane assignment for supported formats, correct failure when scaling or format caps require unavailable overlays, dual-overlay allocation for over-wide planes, and hardware overlays being disabled when released.
