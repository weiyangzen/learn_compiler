# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_acp.h

## Purpose
`amdgpu_acp.h` declares the AMDGPU ACP device-state structure and the ACP IP block descriptor used to register audio co-processor support with the AMDGPU IP lifecycle.

## Important APIs/Data Structures
- `struct amdgpu_acp` contains the parent `struct device`, CGS device pointer, ACP private pointer, MFD cell array, resource array, and ACP generic PM domain pointer.
- `extern const struct amdgpu_ip_block_version acp_ip_block` exposes the ACP IP block implementation from `amdgpu_acp.c`.

## Control Flow
This header has no runtime control flow. It defines the fields that `amdgpu_acp.c` populates and later tears down.

## Dependencies
The header includes `<linux/mfd/core.h>` for `struct mfd_cell`. Other referenced types are supplied by AMDGPU and ACP code that includes this header.

## Integration Points
`struct amdgpu_acp` is embedded conditionally in `struct amdgpu_device` when `CONFIG_DRM_AMD_ACP` is enabled. `acp_ip_block` is added to AMDGPU's IP block list so generic device init, suspend, resume, and fini paths can call the ACP callbacks.

## Risks
- Conditional presence of `adev->acp` requires callers to stay inside the same Kconfig guard.
- The structure stores ownership-bearing pointers; lifecycle mismatch can leak MFD resources or leave stale PM domain references.
- Changes to this structure affect both ACP setup and core AMDGPU device layout.

## Test/Build Signals
Compile with `CONFIG_DRM_AMD_ACP` enabled is the primary build signal. Runtime signals include populated `adev->acp` fields after ACP init and cleanly cleared child resources after ACP fini.
