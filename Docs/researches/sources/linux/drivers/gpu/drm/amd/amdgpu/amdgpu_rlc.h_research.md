# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_rlc.h

## Purpose
This header defines AMDGPU RLC firmware table identifiers, RLC table-of-content layouts, RLC function callbacks, RLCG register-access control fields, and the main `struct amdgpu_rlc` state embedded in the graphics subsystem.

## Important APIs/Data Structures
The file defines legacy, SOC21, and SOC24 firmware ID enums, `RLC_TABLE_OF_CONTENT`, `RLC_TABLE_OF_CONTENT_V2`, `struct amdgpu_rlc_funcs`, `struct amdgpu_rlcg_reg_access_ctrl`, and `struct amdgpu_rlc`. The RLC state tracks save/restore BOs, clear-state BOs, CP table BOs, safe-mode state per RLC instance, firmware offsets/sizes/pointers, autoload and TOC buffers, RLCG support, and register access controls.

## Control Flow
This header provides declarations only. At runtime, graphics IP code fills `amdgpu_rlc.funcs` and firmware metadata, and common RLC code uses the callbacks to query enablement, enter/exit safe mode, initialize/resume/stop/reset/start RLC, provide clear-state buffers, update SPM VMID, and validate RLCG register access ranges.

## Dependencies
It includes `clearstate_defs.h` and refers to `struct amdgpu_device` and `struct amdgpu_ring` through callback signatures. The firmware ID values must align with firmware table-of-content formats consumed by PSP/RLC loading paths.

## Integration Points
Graphics initialization, firmware loading, power-gating, clock-gating, SR-IOV RLCG register access, and CP/RLC clear-state setup all depend on this state. `amdgpu_reg_access.c` checks `adev->gfx.rlc.rlcg_reg_access_supported` and `is_rlcg_access_range` when choosing virtualized register access paths.

## Risks
The large firmware metadata structure is version-sensitive and can become inconsistent with firmware header evolution. Bitfield table layouts depend on compiler and ABI expectations already used in the kernel source. RLCG register access control arrays must be initialized per instance before virtualized register reads/writes use them.

## Test/Build Signals
Build coverage requires all graphics IP implementations to provide compatible callback tables. Runtime signals include successful RLC firmware parsing, safe-mode state transitions, clear-state/restore object allocation, and correct RLCG register access behavior under SR-IOV.
