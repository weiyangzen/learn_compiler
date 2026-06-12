# Research: sources/linux/include/drm/drm_mode_config.h

## Purpose
`drm_mode_config.h` declares the global KMS mode-configuration state for a DRM device. It centralizes modeset callbacks, object ID management, global object lists, connector polling, property objects, framebuffer limits, cursor hints, quirks, and suspend state.

## Important APIs/Data Structures
- `struct drm_mode_config_funcs` is the driver global modeset callback table: framebuffer creation, custom format info, device-wide mode validation, atomic check/commit, and optional atomic state subclass hooks.
- `struct drm_mode_config` stores locks (`mutex`, `connection_mutex`, `idr_mutex`, `fb_lock`, `blob_lock`, connector spinlock, panic lock), object IDRs, framebuffer/connector/encoder/plane/colorop/CRTC/property/private-object lists, polling work, dozens of standard properties, dumb-buffer hints, modifier flags, cursor dimensions, suspend state, and helper-private callbacks.
- `drmm_mode_config_init()` initializes managed mode config; `drm_mode_config_init()` is a deprecated unmanaged-name wrapper; `drm_mode_config_reset()` and `drm_mode_config_cleanup()` reset/tear down state.

## Control Flow
Drivers initialize mode config early, set dimensions/properties/callbacks, register KMS objects into the lists and IDR, and expose modeset ioctls. Atomic userspace requests run through `atomic_check()` to validate state and `atomic_commit()` to apply it. Framebuffer creation calls `fb_create()` after core metadata checks. Suspend/resume helpers store and restore `suspend_state`.

## Dependencies
The header includes Linux mutex, types, IDR, workqueue, llist, and `drm_modeset_lock.h`. It forward-declares DRM file/device/atomic state/framebuffer command/format/mode types and references many KMS object/property types declared elsewhere.

## Integration Points
This is the hub for KMS: modeset locks, object IDs, connector iteration, framebuffer lists, atomic helpers, property creation/attachment, output polling, writeback properties, panic display locking, and helper suspend/resume. Other headers in this work item depend on this configuration directly or indirectly.

## Risks
Locking is subtle: `mutex` is a legacy broad lock, `connection_mutex` protects connector state/routing, IDRs and blobs have separate mutexes, and connector lists use spinlock/llist plus deferred work. Atomic `atomic_commit()` is not allowed to return `-EINVAL` or `-EDEADLK`; those belong in check/locking. Legacy framebuffer modifier quirks can affect userspace ABI. New drivers should not set `fb_modifiers_not_supported`.

## Test/Build Signals
Build requires the rest of DRM KMS object declarations. Tests should cover managed init/cleanup, framebuffer creation metadata/modifier behavior, atomic check versus commit error paths, object ID allocation, connector list iteration/free work, property blob locking, output polling flags, suspend/resume state, and quirk flags for legacy ADD_FB behavior.
