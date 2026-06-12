# Research: sources/linux/drivers/gpu/drm/amd/acp/Kconfig

## Purpose

This Kconfig fragment defines AMD ACP, the Audio CoProcessor support integrated with the AMDGPU DRM driver. It enables ACP hardware support needed for I2S audio on AMD APUs using an I2S codec.

## Important APIs/Data Structures

`CONFIG_DRM_AMD_ACP` is a boolean option inside the `ACP (Audio CoProcessor) Configuration` menu. It selects `MFD_CORE` and conditionally `PM_GENERIC_DOMAINS` when power management is enabled.

## Control Flow

The menu is visible only when `DRM_AMDGPU` is enabled. Selecting `DRM_AMD_ACP` wires ACP support into the AMDGPU build through AMDGPU's build system and the ACP Makefile variable.

## Dependencies

The menu and option both depend on `DRM_AMDGPU`. Additional selected facilities are MFD core and, under `PM`, generic power domains.

## Integration Points

This Kconfig is sourced by `drivers/gpu/drm/amd/amdgpu/Kconfig`. Its selected code is represented in this work item by `acp_hw.c` and `acp_gfx_if.h`; the wider AMDGPU build consumes `AMD_ACP_FILES` from the ACP Makefile.

## Risks

ACP is not an independent driver in this fragment; it is a sub-component of AMDGPU. Enabling it without matching AMDGPU integration points would not expose useful functionality. Power-domain and MFD selections must match the actual platform integration used by ACP devices.

## Test/Build Signals

Build signals include the ACP menu appearing under AMDGPU and ACP objects being included when `CONFIG_DRM_AMD_ACP=y`. Runtime signals include AMDGPU successfully initializing ACP on supported APUs and audio drivers finding the ACP DMA engine.
