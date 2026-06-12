# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/gmc_v7_0.h

## Purpose
This header exposes the GMC v7 block descriptors used by CIK-era AMDGPU devices. It is the public declaration point for the v7.0 and v7.4 variants implemented in `gmc_v7_0.c`.

## Important APIs/Data Structures
The file declares `gmc_v7_0_ip_block` and `gmc_v7_4_ip_block`, both `const struct amdgpu_ip_block_version`. The descriptors share the generation's GMC function table in the implementation while carrying different minor version metadata.

## Control Flow
There is no runtime logic. The include guard wraps two extern declarations, and all lifecycle behavior is reached indirectly after another compilation unit selects one of the exported descriptors.

## Dependencies
The header relies on AMDGPU core definitions for `struct amdgpu_ip_block_version`. It does not include the core header itself, matching the local pattern for AMDGPU generation headers where includers already pull in shared definitions.

## Integration Points
ASIC setup code can include this header to register the GMC block for Bonaire, Hawaii, Topaz, and related CIK devices. Once selected, the descriptor connects the common AMDGPU IP framework to v7 memory controller, GART, VM fault, clock-gating, and reset callbacks.

## Risks
The header is small, so risk centers on symbol drift. Removing or renaming either descriptor in the implementation would break link-time integration; using the wrong descriptor for a chip would expose the right callbacks but incorrect reported GMC version metadata.

## Test/Build Signals
Compilation should confirm the declarations match the implementation, and linking should resolve both descriptors. Runtime smoke signals include AMDGPU logging the v7 GMC block, loading the correct MC firmware where required, and completing GART enablement.
