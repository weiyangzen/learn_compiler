# Research: sources/linux/include/drm/drm_kunit_helpers.h

## Purpose
`drm_kunit_helpers.h` declares helper APIs for DRM KUnit tests. It provides managed mock device allocation, DRM device allocation with fake drivers, atomic state allocation, simple plane/CRTC creation, connector enablement, and display mode cleanup helpers.

## Important APIs/Data Structures
- `drm_kunit_helper_alloc_device()` and `drm_kunit_helper_free_device()` create/free a parent `struct device` for tests.
- `__drm_kunit_helper_alloc_drm_device_with_driver()` is the underlying allocation routine for typed test DRM devices.
- `drm_kunit_helper_alloc_drm_device_with_driver()` casts the allocated `drm_device` container back to the requested enclosing type.
- `drm_kunit_helper_alloc_drm_device()` builds a minimal `drm_driver` with requested feature bits and allocates a DRM device.
- Helpers create atomic state, primary planes, CRTCs, enable a CRTC/connector pair, add KUnit mode destroy actions, and create a mode from a CEA VIC.

## Control Flow
A test allocates a parent device, then allocates a typed DRM device using either an explicit driver or feature bits. Device-managed allocations tie the fake driver and DRM device to the test/device lifecycle. Tests can then create KMS objects and atomic state, enable a simple pipeline, and register cleanup actions for display modes.

## Dependencies
The header includes `drm_drv.h`, Linux device allocation support, and KUnit test APIs. It forward-declares DRM connector, CRTC, plane, helper func tables, atomic state, modeset acquire context, and display mode types.

## Integration Points
These helpers integrate KUnit-managed cleanup with `devm_drm_dev_alloc()`, DRM driver feature flags, atomic modeset test setup, and CEA mode construction. They are intended for in-tree DRM unit tests rather than production drivers.

## Risks
The typed allocation macros rely on correct container type and member offset. The inline allocator asserts that the fake driver allocation succeeds, so allocation failure is a test failure rather than a recoverable condition. Tests must pass a parent device created by the matching helper so managed cleanup and driver lifetime are coherent.

## Test/Build Signals
The header requires KUnit support and DRM test builds. Build failures would surface missing forward declarations or mismatched helper signatures. Useful tests are exactly its consumers: mock DRM device allocation, feature flag propagation, atomic state allocation with acquire contexts, simple CRTC/plane setup, connector enablement, and cleanup action execution.
