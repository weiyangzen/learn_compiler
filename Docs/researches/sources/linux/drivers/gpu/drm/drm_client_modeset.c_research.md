# Research: sources/linux/drivers/gpu/drm/drm_client_modeset.c

## Purpose

This file implements display probing, mode selection, CRTC assignment, initial modeset commits, DPMS, rotation handling, and vblank throttling for DRM kernel clients. It is the modeset engine used by clients such as fbdev that need a reasonable default display configuration.

## Important APIs/Data Structures

- Public APIs include `drm_client_modeset_create()`, `drm_client_modeset_free()`, `drm_client_modeset_probe()`, `drm_client_rotation()`, `drm_client_modeset_check()`, `drm_client_modeset_commit_locked()`, `drm_client_modeset_commit()`, `drm_client_modeset_dpms()`, and `drm_client_modeset_wait_for_vblank()`.
- `client->modesets` is an array of `struct drm_mode_set`, one per CRTC plus a terminating zero entry.
- `struct drm_client_offset` stores x/y placement for tiled or multi-output configurations.
- Selection state is tracked through temporary connector arrays, mode arrays, CRTC arrays, enabled flags, and tile offsets.
- `DRM_CLIENT_MAX_CLONED_CONNECTORS` limits cloned connectors on a single-CRTC device.

## Control Flow

- `drm_client_modeset_create()` allocates one modeset per CRTC, initializes `client->modeset_mutex`, records each CRTC, and allocates connector pointer arrays. Single-CRTC devices get extra connector slots for clone mode.
- `drm_client_modeset_probe()` gathers connectors, fills modes under `mode_config.mutex`, decides which connectors are enabled, tries firmware configuration first, falls back to clone or preferred-mode selection, picks CRTCs recursively, and writes the resulting modes/connectors/offsets into `client->modesets`.
- Mode selection prefers kernel command-line user modes, then preferred modes within max width/height, then the first available mode. Tiled connectors receive special handling for tile presence, tile offsets, and fallback to non-tiled modes.
- `drm_client_firmware_config()` uses existing atomic connector state from firmware/boot configuration when possible, but rejects cloned or incomplete configurations that would produce worse initial results.
- `drm_client_pick_crtcs()` recursively scores CRTC assignments using connection status, command-line modes, and preferred modes, while avoiding unsupported cloning on multi-CRTC hardware.
- Atomic commit setup disables non-primary planes, resets plane rotation, applies supported panel/cmdline rotation to primary planes, calls `__drm_atomic_helper_set_config()`, and either checks or commits the atomic state with deadlock backoff.
- Legacy commit disables non-primary planes, clears cursor planes where supported, resets rotation properties, and calls `drm_mode_set_config_internal()`.
- DPMS maps atomic drivers to active on/off commits and uses connector `dpms()` callbacks for legacy drivers. Vblank wait obtains an internal DRM master, checks vblank availability, waits for one vblank, and releases the reference.

## Dependencies

- DRM connector, CRTC, encoder, plane, mode, EDID, atomic, modeset-lock, and client APIs.
- Internal DRM master acquisition helpers prevent conflicts with an active userspace master during client commits or vblank waits.
- Connector `fill_modes()`, encoder possible-CRTC masks, plane rotation properties, and driver atomic/legacy modeset support.
- Optional KUnit inclusion through `CONFIG_DRM_KUNIT_TEST` pulls in `tests/drm_client_modeset_test.c`.

## Integration Points

- `drm_client_init()` creates this modeset state for internal clients, and hotplug callbacks typically call `drm_client_modeset_probe()` followed by a commit.
- fbdev and bootsplash clients use this file to light up displays before userspace modesetting takes over.
- Firmware boot configuration can be preserved for atomic drivers when connector state is complete and non-cloned.
- Plane rotation support integrates panel orientation and kernel command-line rotation into the initial primary-plane state.

## Risks

- The probe path combines connector locks, client mutexes, and modeset locks; lock ordering and `-EDEADLK` retry behavior are important.
- Mode arrays store duplicated modes that must be destroyed on every error path. Leaks or stale pointers would affect repeated hotplug probing.
- Tiled-display logic is complicated and can produce surprising fallback behavior when not all tiles are present or tile modes exceed client size limits.
- Firmware configuration is intentionally conservative. Changes to fallback criteria can regress boot display behavior.
- `drm_client_modeset_wait_for_vblank()` indexes `client->modesets[crtc_index]` directly, so callers must pass a valid CRTC index.

## Test/Build Signals

- Build signal includes exported modeset helper symbols and optional KUnit compilation under `CONFIG_DRM_KUNIT_TEST`.
- Runtime signals include KMS debug logs for connector enablement, mode choice, CRTC assignment, firmware fallback, and commit results.
- Behavioral tests should cover no connectors, forced-off connectors, command-line modes, cloned single-CRTC setups, multi-CRTC assignments, tiled panels, rotation support, atomic check-only commits, legacy commits, DPMS off/on, and vblank waits under master contention.
