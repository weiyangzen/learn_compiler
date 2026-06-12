# Research: sources/linux/drivers/gpu/drm/drm_privacy_screen.c

## Purpose

This file implements the DRM privacy-screen class used to connect non-KMS privacy-screen providers with KMS connector properties. It manages static lookup entries, provider device registration, state get/set operations, sysfs readouts, and notifier delivery for external privacy-screen state changes.

## Important APIs/Data Structures

Global lists track `struct drm_privacy_screen_lookup` entries and registered `struct drm_privacy_screen` devices, protected by separate mutexes. Provider devices expose read-only `sw_state` and `hw_state` sysfs attributes.

Important exported APIs include `drm_privacy_screen_lookup_add()`, `drm_privacy_screen_lookup_remove()`, `drm_privacy_screen_get()`, `drm_privacy_screen_put()`, `drm_privacy_screen_set_sw_state()`, `drm_privacy_screen_get_state()`, notifier register/unregister helpers, `drm_privacy_screen_register()`, `drm_privacy_screen_unregister()`, and `drm_privacy_screen_call_notifier_chain()`.

## Control Flow

Consumers call `drm_privacy_screen_get()` with a device and connector ID. The lookup list is searched using fuzzy specificity: device plus connector is preferred over device-only or connector-only matches. The selected provider name is resolved against the registered privacy-screen device list, returning `-ENODEV` if no lookup exists and `-EPROBE_DEFER` if the provider has not registered yet.

Providers call `drm_privacy_screen_register()`, which allocates a class device, initializes locking and the notifier chain, reads initial hardware state through provider ops, registers the device, and adds it to the device list. `drm_privacy_screen_set_sw_state()` updates requested software state or calls the provider set hook when hardware is not locked and state actually needs changing.

## Dependencies

The implementation depends on Linux device core, mutexes, lists, blocking notifier chains, and DRM privacy-screen machine/consumer/driver headers. It also depends on the global `drm_class` created by DRM sysfs initialization.

## Integration Points

KMS connector helpers use `drm_privacy_screen_get()` and state APIs to back the standard privacy-screen connector properties. Platform or firmware drivers register provider devices and call the notifier when hotkeys or firmware change the privacy state externally.

## Risks

Provider lookup is name-based and static, so mismatched provider names or missing architecture lookup setup causes `-ENODEV` or probe deferral. `set_sw_state` deliberately allows software requests while hardware is locked, but providers must later honor stored state when unlocked. Notifiers are called without the privacy-screen lock, so provider drivers must update state before notification.

## Test/Build Signals

Build signals include the exported privacy-screen symbols and references to `drm_class`. Runtime tests should cover provider registration/unregistration, lookup specificity, probe deferral ordering, sysfs `sw_state`/`hw_state` values, state setting while locked/unlocked, and notifier delivery for external changes.
