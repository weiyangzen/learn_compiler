# Research: sources/linux/drivers/gpu/drm/tests/drm_managed_test.c

## Purpose
This KUnit suite verifies DRM-managed action lifetime behavior. It checks that actions registered through `drmm_add_action_or_reset()` run when explicitly released and when the DRM device/device lifetime is torn down.

## Important APIs/data structures
- `struct managed_test_priv` stores the mock `drm_device`, an `action_done` flag, and a wait queue used to observe asynchronous cleanup.
- `drm_action()` is the registered DRM-managed callback; it flips `action_done` and wakes the wait queue.
- `drm_test_managed_release_action()` covers explicit `drmm_release_action()`.
- `drm_test_managed_run_action()` covers implicit action execution during `drm_kunit_helper_free_device()`.

## Control flow
The suite init allocates persistent private state, a KUnit mock device, and a DRM device. Each test registers `drm_action`, registers the DRM device, and then triggers cleanup either by calling `drmm_release_action()` or by unregistering/freeing the device. The test waits up to `TEST_TIMEOUT_MS` for the action flag to become true.

## Dependencies
The tests depend on DRM driver registration, DRM managed-resource APIs, KUnit resource allocation, wait queues, and the shared DRM KUnit helper functions for fake device/DRM allocation.

## Integration points
The suite protects the contract used by DRM drivers for device-scoped cleanup actions. It also validates that the KUnit helper device path is close enough to real device lifetime to run DRM-managed release hooks.

## Risks
The timeout is intentionally short at 100 ms; heavy or instrumented test environments could expose scheduling sensitivity. `priv->action_done` must remain allocated beyond DRM/device teardown, which is why the DRM device is allocated separately from the KUnit private object.

## Test/build signals
The KUnit suite name is `drm_managed`. Passing tests signal that explicit and implicit DRM-managed action release paths execute and wake waiters during mock DRM device teardown.
