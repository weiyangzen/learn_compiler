# Research: sources/linux/drivers/gpu/drm/drm_mode_config.c

## Purpose

This file initializes, registers, resets, validates, and tears down the DRM mode-setting configuration stored in `drm_device.mode_config`. It also implements the userspace resources ioctl, creates the standard KMS properties, manages global mode object ID allocators and lists, and performs consistency validation across CRTCs, encoders, planes, connectors, colorops, framebuffers, and private objects.

## Important APIs/Data Structures

- `struct drm_mode_config` is the central state container initialized by `drmm_mode_config_init()`.
- Public lifecycle helpers include `drm_modeset_register_all()`, `drm_modeset_unregister_all()`, `drm_mode_config_reset()`, `drmm_mode_config_init()`, `drm_mode_config_cleanup()`, and `drm_mode_config_validate()`.
- `drm_mode_getresources()` implements the resource enumeration ioctl using `struct drm_mode_card_res`.
- Standard properties created here include plane geometry properties, `FB_ID`, `CRTC_ID`, fence properties, `ACTIVE`, `MODE_ID`, VRR, color-management LUT/CTM properties, background color, format modifier blobs, and size hints.
- Internal state uses mutexes, a modeset lock, IDR/IDA allocators, object lists, framebuffer/blob locks, connector free work, and connector list spinlocks.

## Control Flow

- `drm_modeset_register_all()` registers planes, CRTCs, encoders, then connectors. On failure it unwinds previously registered classes in reverse order. `drm_modeset_unregister_all()` performs the matching unregister sequence.
- `drm_mode_getresources()` checks `DRIVER_MODESET`, copies framebuffer IDs owned by the file, reports min/max dimensions, enumerates leased CRTCs and connectors, enumerates encoders, and hides writeback connectors from clients that did not opt in.
- `drm_mode_config_reset()` walks colorops, planes, CRTCs, encoders, and connectors and invokes each object's reset callback when present.
- `drmm_mode_config_init()` initializes all locks, lists, ID allocators, connector cleanup work, and standard properties. It also performs a lockdep-only reservation-lock interaction check before registering managed cleanup with `drmm_add_action_or_reset()`.
- `drm_mode_config_cleanup()` destroys encoders, drops connector refs and flushes deferred connector freeing, destroys properties, colorops, planes, CRTCs, property blobs, and leaked framebuffers, then destroys ID allocators and finalizes the connection mutex.
- `drm_mode_config_validate()` normalizes encoder `possible_clones`, warns on asymmetric or out-of-range clone and CRTC masks, checks CRTC primary/cursor plane setup, and verifies that the number of primary planes matches the number of CRTCs.

## Dependencies

- DRM subsystem helpers for planes, CRTCs, encoders, connectors, framebuffers, colorops, properties, blobs, modeset locks, leases, managed device cleanup, and logging.
- Linux IDR/IDA, mutex, spinlock, workqueue, user-copy, and DMA reservation primitives.
- Internal DRM headers provide registration/unregistration and connector cleanup helpers.

## Integration Points

- DRM drivers call `drmm_mode_config_init()` during device setup before creating KMS objects and rely on managed cleanup at device teardown.
- Userspace obtains global KMS object IDs through `drm_mode_getresources()`, with lease filtering applied to CRTCs and connectors.
- Atomic and legacy object property code depends on the standard properties stored in `dev->mode_config`.
- PM and driver reset paths call `drm_mode_config_reset()` to reinitialize software and hardware state after object creation or resume.
- Driver bring-up can use `drm_mode_config_validate()` to catch topology mistakes before userspace starts modesetting.

## Risks

- Cleanup assumes effectively single-threaded teardown. Concurrent access to mode lists or framebuffers during cleanup can violate the function's locking assumptions.
- Standard property creation is all-or-error; missing any property during init triggers cleanup, so additions must preserve unwind behavior.
- `drm_mode_getresources()` includes a FIXME about connectors being visible before fully initialized if drivers register too early.
- Leaked connectors and framebuffers are reported but not necessarily recoverable as a correct driver state.
- Encoder clone and CRTC masks are represented as 32-bit masks, so drivers with many objects or incorrect bit assignments can trigger warnings or undefined topology exposure.

## Test/Build Signals

- Build coverage is indicated by exported `drmm_mode_config_init()`, `drm_mode_config_reset()`, and `drm_mode_config_cleanup()` symbols plus internal ioctl linkage.
- A successful KMS driver initialization should create all standard properties and leave all object counters at known zero values before object creation.
- `drm_mode_getresources()` tests should cover leased versus unleased objects, writeback connector hiding, and short user buffers where counts exceed copied IDs.
- Validation signals are WARN messages for missing primary planes, cursor API conflicts, bad possible masks, duplicate primary/cursor assignment, and primary-plane count mismatches.
- Teardown diagnostics include connector leak messages and leaked framebuffer dumps through `drm_framebuffer_print_info()`.
