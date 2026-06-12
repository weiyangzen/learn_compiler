# Research: sources/linux/drivers/gpu/drm/vc4/tests/vc4_mock_plane.c

## Purpose
Provides a KUnit helper for creating a primary DRM plane for VC4 mock devices.

## Important APIs/Data Structures
- `vc4_dummy_plane()` asserts the requested type is `DRM_PLANE_TYPE_PRIMARY` and calls `drm_kunit_helper_create_primary_plane()`.

## Control Flow
- Mock topology creation requests one primary plane per dummy pipe and passes it to CRTC initialization.

## Dependencies
- Depends on DRM KUnit helper plane creation and KUnit assertions.

## Integration Points
- Called by `vc4_mock.c` for each mock pipe.

## Risks
- Only primary planes are supported; extending tests to cursor or overlay planes requires new helper behavior.

## Test/Build Signals
- Test signal is a non-error plane pointer during mock construction.
