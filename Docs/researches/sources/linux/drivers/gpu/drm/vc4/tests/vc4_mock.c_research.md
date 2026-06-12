# Research: sources/linux/drivers/gpu/drm/vc4/tests/vc4_mock.c

## Purpose
Builds mock VC4 and VC5 DRM devices for KUnit tests with representative pixel valve, encoder, connector, and HVS topology.

## Important APIs/Data Structures
- `vc4_mock_device()` and `vc5_mock_device()` allocate registered mock devices.
- Descriptor macros define mock pipes and outputs for VC4 and VC5 topologies.
- `__mock_device()` allocates a KUnit DRM device, sets generation, allocates HVS, builds pipes, loads KMS, registers DRM, and registers cleanup action.

## Control Flow
- For each pipe descriptor, the builder creates a primary plane, dummy CRTC using real VC4 CRTC init helpers, then dummy outputs with encoder/connector pairs.
- KMS load and DRM registration make the mock usable by atomic tests.

## Dependencies
- Depends on DRM KUnit helpers, VC4 KMS/HVS allocation, CRTC data definitions, dummy object helpers, and KUnit assertions.

## Integration Points
- Used by `vc4_test_pv_muxing.c` to exercise FIFO/channel assignment on realistic topologies.

## Risks
- Mock topology must track real hardware constraints; stale descriptors can let tests pass while real systems fail or vice versa.

## Test/Build Signals
- Test signal is successful construction of mock devices during KUnit suite init.
