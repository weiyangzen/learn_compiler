# Research: sources/linux/include/drm/drm_privacy_screen_driver.h

## Purpose
`drm_privacy_screen_driver.h` declares the provider-side privacy-screen API used by hardware drivers to register privacy screen devices, implement state callbacks, and notify consumers.

## Important APIs/Data Structures
`struct drm_privacy_screen_ops` provides `set_sw_state()` and `get_hw_state()` callbacks. `struct drm_privacy_screen` stores a device, mutex, global list link, blocking notifier head, ops pointer, software and hardware state, and driver private data. APIs include `drm_privacy_screen_get_drvdata()`, `drm_privacy_screen_register()`, `drm_privacy_screen_unregister()`, and `drm_privacy_screen_call_notifier_chain()`.

## Control Flow
A provider registers a screen under a parent device with callback operations and private data. The core calls `get_hw_state()` before sysfs registration and calls `set_sw_state()` with the privacy-screen lock held when consumers request changes. Providers update `sw_state` and `hw_state`, then call the notifier chain when state changes.

## Dependencies
The header depends on Linux device, list, mutex, blocking notifier infrastructure, and DRM connector privacy status definitions.

## Integration Points
Provider objects are consumed through `drm_privacy_screen_consumer.h`, exposed through sysfs via their embedded device, and can be matched to consumers through machine lookup entries.

## Risks
The provider must update both software and hardware state consistently under the lock. `ops` becomes `NULL` after unregister, so consumers and notifiers must tolerate teardown. Blocking notifier callbacks can introduce ordering and sleeping constraints.

## Test/Build Signals
Tests should cover registration, initial hardware-state refresh, state transitions, locked-state behavior enforced by core, notifier callbacks, drvdata access, and unregister while consumers hold references.
