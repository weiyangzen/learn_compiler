# Research: sources/linux/drivers/gpu/drm/vc4/tests/vc4_mock_crtc.c

## Purpose
Creates dummy VC4 CRTCs for KUnit tests using the real VC4 CRTC initialization path and selected atomic helpers.

## Important APIs/Data Structures
- `vc4_mock_pv()` allocates `struct vc4_dummy_crtc` and calls `__vc4_crtc_init()`.
- Dummy CRTC funcs delegate state reset/duplicate/destroy to VC4 CRTC helpers, and atomic check to `vc4_crtc_atomic_check()`.

## Control Flow
- The mock builder allocates a managed dummy CRTC, initializes it with a supplied plane and `vc4_crtc_data`, asserts success, and returns it to the mock topology builder.

## Dependencies
- Depends on DRM modeset helper vtables, atomic state helpers, VC4 CRTC internals, and KUnit assertions.

## Integration Points
- Called by `vc4_mock.c` while constructing VC4/VC5 mock pipes.

## Risks
- Because it uses real VC4 CRTC state callbacks, changes to CRTC state requirements can break tests if mock allocation does not initialize new fields.

## Test/Build Signals
- Test signal is successful `__vc4_crtc_init()` for every mock pipe.
