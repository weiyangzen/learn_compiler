# Research: sources/linux/drivers/gpu/drm/vc4/tests/vc4_mock.h

## Purpose
Declares shared VC4 KUnit mock helpers and wrapper structures for dummy planes, CRTCs, outputs, and mock device creation.

## Important APIs/Data Structures
- `vc4_find_crtc_for_encoder()` asserts exactly one possible CRTC and returns it.
- `struct vc4_dummy_crtc` and `struct vc4_dummy_output` wrap real VC4/DRM objects for tests.
- Prototypes expose dummy plane, CRTC, output, mock device, and atomic output add/delete helpers.

## Control Flow
- Tests include this header to assemble mock devices and manipulate atomic states by encoder type.

## Dependencies
- Depends on VC4 driver internal types, DRM encoder/CRTC iteration, and KUnit assertions.

## Integration Points
- Shared by all VC4 mock and PV muxing test files in this group.

## Risks
- `vc4_find_crtc_for_encoder()` assumes single-CRTC encoders; tests using multi-CRTC encoders would need a different helper.

## Test/Build Signals
- Build signal is consistent declarations for all mock test objects.
