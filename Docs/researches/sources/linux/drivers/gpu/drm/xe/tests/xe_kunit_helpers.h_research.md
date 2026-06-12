# Research: sources/linux/drivers/gpu/drm/xe/tests/xe_kunit_helpers.h

## Purpose
This header declares shared Xe KUnit helper functions for fake and live device setup.

## Important APIs/Data Structures
It forward-declares `struct device`, `struct kunit`, and `struct xe_device`, and declares `xe_kunit_helper_alloc_xe_device()`, `xe_kunit_helper_xe_device_test_init()`, and `xe_kunit_helper_xe_device_live_test_init()`.

## Control Flow
There is no executable flow; it exposes prototypes to test files.

## Dependencies
The header has no includes, relying on forward declarations to keep dependencies minimal.

## Integration Points
It is included by KUnit test suites that need fake Xe devices or live device setup callbacks.

## Risks
Prototype drift with the C implementation would break builds. Forward declarations mean callers needing struct internals must include additional headers.

## Test/Build Signals
Build success of dependent KUnit suites validates the declarations.
