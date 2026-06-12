# Research: sources/linux/drivers/gpu/drm/vkms/tests/vkms_config_test.c

## Purpose
Provides KUnit coverage for the VKMS configuration model: object creation/destruction, default topology generation, topology validation, possible-link xarray iteration, cross-config rejection, plane lookup by type, and connector status accessors.

## Important APIs/Data Structures
Exercises `struct vkms_config`, `vkms_config_plane`, `vkms_config_crtc`, `vkms_config_encoder`, and `vkms_config_connector`. Uses APIs from `vkms_config.h`, including create/destroy functions, default creation, validation, iteration macros, attach/detach helpers, plane type/default pipeline accessors, CRTC writeback accessors, primary/cursor lookup, and connector status accessors.

## Control Flow
The suite creates test configurations, mutates their topology, validates expected true/false states, and destroys objects to confirm list updates. Parameterized default-config cases cover all combinations of cursor, writeback, overlay, and default color pipeline flags. Validation tests intentionally remove required planes/CRTCs/encoders/connectors or over-create objects to exercise limit checks.

## Dependencies
Depends on KUnit and `vkms_config.h`, plus the KUnit-exported config functions from `vkms_config.c`. It imports `EXPORTED_FOR_KUNIT_TESTING`.

## Integration Points
Directly validates the model consumed by module parameters, configfs device creation, debugfs reporting, and VKMS device creation. It also guards invariants expected by CRTC/plane/encoder/connector initialization code.

## Risks
The tests cover in-memory configuration behavior, not configfs locking, active-device mutation, DRM object creation, or hotplug behavior. Because helper functions count list nodes in test-only ways, they validate list contents but not every lifetime path during real device teardown.

## Test/Build Signals
No KUnit run was executed. Expected suite name is `vkms-config`; it is built through `vkms-kunit-tests.o` when `CONFIG_DRM_VKMS_KUNIT_TEST` is enabled.
