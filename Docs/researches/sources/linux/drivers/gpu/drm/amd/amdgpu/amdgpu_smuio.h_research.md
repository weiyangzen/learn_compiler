# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_smuio.h

## Purpose
This header defines the AMDGPU SMUIO abstraction for ROM access offsets, clock-gating state, topology identity, package type, platform feature queries, and GPU clock counter access.

## Important APIs/Data Structures
`enum amdgpu_pkg_type` identifies package classes such as APU, CEM, OAM, BB, and unknown. `struct amdgpu_smuio_mcm_config_info` carries socket and die IDs. `struct amdgpu_smuio_funcs` is a callback table for ROM index/data offsets, ROM clock gating, clock-gating state, die/socket IDs, package type, XGMI host support, Ethernet-switch connectivity, custom HBM support, and GPU clock counter. `struct amdgpu_smuio` wraps the callback table.

## Control Flow
The header has no executable logic. Runtime behavior is determined by ASIC-specific SMUIO code that fills `amdgpu_smuio.funcs` and by callers dispatching through those function pointers.

## Dependencies
It refers to `struct amdgpu_device` and basic kernel integer/bool types through the surrounding AMDGPU include context. It does not include `amdgpu.h` directly in this file.

## Integration Points
ROM access, clock-gating reporting, multi-chip-module topology, package-specific behavior, XGMI support checks, HBM feature checks, and time/counter queries use this callback ABI.

## Risks
All behavior is optional callback based; callers must check callback availability unless the active ASIC guarantees a function. Package and topology values influence platform behavior, so wrong callback implementations can misclassify hardware.

## Test/Build Signals
Build signals include ASIC SMUIO implementations matching this callback table. Runtime signals include correct socket/die IDs, package type reporting, ROM access through returned offsets, clock-gating state reporting, and GPU clock counter reads.
