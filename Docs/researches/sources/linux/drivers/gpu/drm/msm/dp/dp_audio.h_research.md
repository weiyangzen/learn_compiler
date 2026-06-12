# Research: sources/linux/drivers/gpu/drm/msm/dp/dp_audio.h

## Purpose
`dp_audio.h` declares the public MSM DP audio object and functions used by the DP display bridge and HDMI-codec integration.

## Important APIs/Data Structures
`struct msm_dp_audio` stores the current lane count and bandwidth code needed for audio programming. Public APIs are `msm_dp_audio_get()`, `msm_dp_audio_put()`, `msm_dp_audio_prepare()`, and `msm_dp_audio_shutdown()`.

## Control Flow
The expected flow is allocation with `msm_dp_audio_get()`, population of link parameters by the DP display/link path, audio codec prepare calling `msm_dp_audio_prepare()` to program and enable audio, shutdown calling `msm_dp_audio_shutdown()` to disable it, and teardown through `msm_dp_audio_put()`.

## Dependencies
The header depends on Linux platform devices and `sound/hdmi-codec.h`; it forward-declares `struct drm_bridge` and references DRM connector types in prototypes.

## Integration Points
DP display code stores a pointer to `struct msm_dp_audio` and bridges codec callbacks to the prepare/shutdown functions. The implementation uses the link register base provided at allocation time.

## Risks
The public struct carries only lane count and bandwidth code, so callers must update those fields consistently with active link training. Calling prepare before display power/link setup can fail or cause stale programming.

## Test/Build Signals
Compile coverage should include HDMI codec support and DP bridge code. Runtime validation should confirm codec callbacks reach the DP audio implementation with current link parameters.
