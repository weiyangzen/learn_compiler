# Research: sources/linux/drivers/gpu/drm/tests/drm_exec_test.c

## Purpose

This file provides KUnit coverage for the DRM execution locking helper. It verifies initialization/finalization, locking a GEM object, unlock/relock behavior, duplicate lock handling, object preparation, array preparation, and repeated use of the `drm_exec_until_all_locked()` control macro.

## Important APIs and Data Structures

- `struct drm_exec_priv` stores the KUnit parent `struct device` and mocked `struct drm_device`.
- `drm_exec_test_init()` allocates the parent device and DRM device with `DRIVER_MODESET`.
- Tests create stack or KUnit-allocated `struct drm_gem_object` objects and initialize them with `drm_gem_private_object_init()`.
- Exercised APIs and macros include `drm_exec_init()`, `drm_exec_fini()`, `drm_exec_until_all_locked()`, `drm_exec_lock_obj()`, `drm_exec_unlock_obj()`, `drm_exec_retry_on_contention()`, `drm_exec_prepare_obj()`, and `drm_exec_prepare_array()`.
- Flags under test include `DRM_EXEC_INTERRUPTIBLE_WAIT` and `DRM_EXEC_IGNORE_DUPLICATES`.

## Control Flow

The fixture creates a minimal DRM device. Each test initializes a `struct drm_exec`, enters the `drm_exec_until_all_locked()` loop, performs one or more lock or prepare operations, retries on contention through the helper macro, asserts a zero return value, and finalizes the exec context. The duplicate test uses `DRM_EXEC_IGNORE_DUPLICATES` to lock the same object twice and then unlocks it before finalization. The array test initializes two GEM objects, prepares both through `drm_exec_prepare_array()`, and finalizes them afterward.

## Dependencies

The test depends on KUnit, Linux module and prime-number headers, DRM exec, device, driver, GEM, and KUnit helper headers. The included `linux/prime_numbers.h` is not directly used in the visible test logic. GEM objects depend on a mocked DRM device with enough GEM infrastructure for private object initialization and reservation locking.

## Integration Points

`drm_exec` coordinates GEM object reservation locking for DRM drivers. These tests exercise the helper's public locking pattern, including the retry loop expected in driver code. They also touch GEM private object lifecycle through `drm_gem_private_object_init()` and `drm_gem_private_object_fini()`.

## Risks

The tests cover single-threaded success paths and duplicate handling, but they do not create actual contention between threads. Stack-allocated GEM objects require careful init/fini balance; most stack cases rely on exec finalization and simple object lifetime, while prepare tests explicitly finalize the GEM object. Any semantic change to the retry macro or duplicate-lock flag could affect the expected zero-return behavior.

## Test and Build Signals

The suite is named `drm_exec` and is registered with `kunit_test_suite()`. Build signals include successful compile against DRM exec and GEM helpers. Runtime signals are successful KUnit cases for sanity, object lock, lock/unlock/relock, duplicate locking, prepare, prepare-array, and multiple loop initialization/finalization.
