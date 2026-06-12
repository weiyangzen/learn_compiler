# Research: sources/linux/drivers/gpu/drm/sti/sti_vtg.h

## Purpose
`sti_vtg.h` is the public interface for the STI Video Timing Generator. It defines event IDs, sync output IDs, opaque type declarations, and the helper functions used by other STI DRM blocks to configure timing and subscribe to VTG interrupts.

## Important APIs/Data Structures
The header forward-declares `struct sti_vtg`, `struct drm_crtc`, `struct drm_display_mode`, and `struct notifier_block`. It defines `VTG_TOP_FIELD_EVENT` and `VTG_BOTTOM_FIELD_EVENT` for notifier callbacks, and `VTG_SYNC_ID_HDMI`, `VTG_SYNC_ID_HDDCS`, `VTG_SYNC_ID_HDF`, and `VTG_SYNC_ID_DVO` for selecting generated sync outputs. Exported functions include `of_vtg_find()`, `sti_vtg_set_config()`, notifier registration/unregistration, and coordinate conversion helpers.

## Control Flow
Consumers normally obtain a VTG pointer from a device-tree node with `of_vtg_find()`, call `sti_vtg_set_config()` during modeset, and register a `notifier_block` to receive field events. Coordinate helpers are pure calculations around DRM timing values and are used while programming visible windows.

## Dependencies
The declarations depend on DRM display-mode and CRTC concepts, Linux notifier blocks, and OF node discovery. The header deliberately keeps the `struct sti_vtg` definition opaque to confine register state to `sti_vtg.c`.

## Integration Points
This header is the bridge between the VTG platform driver and STI encoders/compositors that need generated syncs or field notifications. Sync IDs align with the implementation's four output register banks.

## Risks
The API exposes numeric sync and event IDs without type safety. Clients must pass a valid `drm_crtc` when registering if they expect notifier data to be meaningful. Because the implementation stores one CRTC pointer in the VTG, multiple clients with different CRTCs would not be independently represented.

## Test/Build Signals
Header correctness is validated by all STI DRM files including it compiling cleanly. Runtime validation is indirect: clients can find the VTG, mode configuration succeeds, and notifier callbacks receive expected `VTG_TOP_FIELD_EVENT` or `VTG_BOTTOM_FIELD_EVENT` values.
