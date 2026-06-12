# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/gmc_v8_0.h

## Purpose
This header publishes the GMC v8 generation descriptors used by VI and Polaris-family AMDGPU devices. It lets ASIC initialization code select a v8.0, v8.1, or v8.5 block while the common implementation remains in `gmc_v8_0.c`.

## Important APIs/Data Structures
The exported records are `gmc_v8_0_ip_block`, `gmc_v8_1_ip_block`, and `gmc_v8_5_ip_block`, each a `const struct amdgpu_ip_block_version`. They identify the block as GMC and point to the same v8 lifecycle and GMC callback implementation.

## Control Flow
The file has no executable code. Include guards protect the declarations, and control enters the generation implementation only after a selected descriptor is installed in the device IP block array.

## Dependencies
The declarations require `struct amdgpu_ip_block_version` from AMDGPU core headers. As with nearby generation headers, this file depends on includer context rather than including the full core header itself.

## Integration Points
Consumers are ASIC/IP discovery paths that bind Tonga, Fiji, Carrizo, Stoney, Polaris, and related devices to the v8 GMC implementation. The descriptors become the bridge to memory controller programming, MC firmware loading, GART setup, VM fault IRQ handling, reset hooks, and clock-gating reporting.

## Risks
The main risk is version-to-ASIC mismatch. Since all three descriptors share the same function table, a wrong minor version may not fail immediately but can misrepresent the hardware generation to diagnostics and downstream feature checks.

## Test/Build Signals
Build signals are successful compilation of includers and link resolution of all three descriptors. Runtime signals include correct v8 IP block selection, successful MC firmware request for dGPUs that need it, and working VM/GART setup.
