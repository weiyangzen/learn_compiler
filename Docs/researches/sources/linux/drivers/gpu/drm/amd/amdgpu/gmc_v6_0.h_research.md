# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/gmc_v6_0.h

## Purpose
This header publishes the Southern Islands-era GMC v6 IP block descriptor to the rest of the AMDGPU driver. It is intentionally minimal: the implementation lives in the matching generation source file outside this work item, while this header lets ASIC discovery and IP block assembly reference `gmc_v6_0_ip_block`.

## Important APIs/Data Structures
The only exported symbol is `gmc_v6_0_ip_block`, a `const struct amdgpu_ip_block_version`. That structure is the common AMDGPU registration record containing the block type, version numbers, and lifecycle function table used by the device initialization framework.

## Control Flow
There is no executable control flow in this file. Include guards prevent repeated declarations, and consumers include the header before assigning the v6 GMC block into a device IP block list.

## Dependencies
The declaration depends on the AMDGPU core type definitions being visible before or through the includer. The file itself does not include `amdgpu.h`, so it assumes normal AMDGPU compilation units include the necessary core headers first.

## Integration Points
This header integrates with ASIC-specific block selection code that chooses a GMC implementation based on hardware generation. The exported `amdgpu_ip_block_version` is consumed by the generic IP block scheduler for early init, software init, hardware init, suspend, resume, reset, and fini callbacks.

## Risks
Because this is declaration-only, the main risks are link-time or type-visibility issues: a missing implementation symbol, a stale prototype after changing the implementation, or inclusion from a file that has not seen the `struct amdgpu_ip_block_version` definition.

## Test/Build Signals
Useful signals are compiler success for files that include this header and successful linkage of the `gmc_v6_0_ip_block` symbol. Runtime validation belongs to the implementation: the device should enumerate the GMC v6 block and complete AMDGPU IP initialization on supported hardware.
