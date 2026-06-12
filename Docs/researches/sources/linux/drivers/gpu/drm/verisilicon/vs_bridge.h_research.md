# Research: sources/linux/drivers/gpu/drm/verisilicon/vs_bridge.h

## Purpose
Declares the Verisilicon bridge object and bridge initialization API used by the DRM setup path.

## Important APIs/Data Structures
`enum vs_bridge_output_interface` distinguishes DPI and DP. `struct vs_bridge` wraps `struct drm_bridge`, stores optional encoder/connector pointers, references the owning `struct vs_crtc`, records the downstream bridge, and stores selected output interface. `drm_bridge_to_vs_bridge()` converts from DRM bridge to container.

## Control Flow
The header itself has no runtime flow; it defines the contract consumed by `vs_bridge.c` and `vs_drm.c`. `vs_bridge_init()` is the exported construction entry point.

## Dependencies
Includes Linux types and DRM bridge, connector, and encoder declarations. Forward-declares `struct vs_crtc` to avoid pulling in full CRTC definitions.

## Integration Points
Used by `vs_bridge.c` for implementation and by `vs_drm.c` during per-output initialization after CRTC creation.

## Risks
The structure ties bridge lifetime to DRM-managed allocation in the implementation. Any new output interface must update both this enum and the bridge function selection logic.

## Test/Build Signals
Compile failures here usually indicate mismatched bridge API signatures or missing `VSDC_MAX_OUTPUTS` consumers. Runtime verification is indirect through bridge initialization and attach success.
