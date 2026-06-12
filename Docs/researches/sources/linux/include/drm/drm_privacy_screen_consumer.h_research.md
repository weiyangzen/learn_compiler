# Research: sources/linux/include/drm/drm_privacy_screen_consumer.h

## Purpose
`drm_privacy_screen_consumer.h` declares the consumer-facing API for DRM privacy screens, letting display connector consumers acquire a privacy-screen provider, set software state, read software/hardware state, and subscribe to state notifications.

## Important APIs/Data Structures
The header forward-declares `struct drm_privacy_screen` and exposes `drm_privacy_screen_get()`, `drm_privacy_screen_put()`, `drm_privacy_screen_set_sw_state()`, `drm_privacy_screen_get_state()`, notifier registration, and notifier unregistration. It uses `enum drm_privacy_screen_status` from the connector header.

## Control Flow
A consumer looks up a privacy screen by device and connector ID, keeps the returned reference while controlling it, sets the requested software state, reads both requested and hardware-enforced state, and registers notifiers for provider changes. When `CONFIG_DRM_PRIVACY_SCREEN` is disabled, calls return `-ENODEV` or default disabled states.

## Dependencies
The header depends on Linux device declarations and `drm_connector.h` for privacy-screen status values and notifier-related types.

## Integration Points
It integrates display connectors with privacy-screen providers registered through `drm_privacy_screen_driver.h` and optional static lookup mappings from `drm_privacy_screen_machine.h`.

## Risks
Consumers must distinguish software request state from hardware state, especially when hardware reports locked states. Disabled-config stubs return disabled values, which can mask feature absence if callers do not check acquisition errors.

## Test/Build Signals
Builds should cover privacy-screen enabled and disabled configurations. Runtime tests should validate get/put lifetime, software-state setting, hardware-state reporting, notifier delivery, and fallback behavior when no provider exists.
