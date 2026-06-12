# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/soc15.h

## Purpose
`soc15.h` is the public SOC15 helper interface for AMDGPU files that need SOC15 register descriptors, golden-register programming, GRBM selection, virtualization setup, register-base initialization, and doorbell-index initialization.

## Important APIs/Data Structures
The header declares `vega10_common_ip_block`, `soc15_grbm_select()`, `soc15_set_virt_ops()`, `soc15_program_register_sequence()`, per-family register-base initializers, `aqua_vanjaram_init_soc_config()`, `aqua_vanjaram_get_reg_state()`, and doorbell initializers. Key structs are `soc15_reg_golden`, `soc15_reg_rlcg`, `soc15_reg`, `soc15_reg_entry`, `soc15_allowed_register_entry`, and `soc15_ras_field_entry`.

## Control Flow
This header has no runtime control flow; it shapes control flow in users by standardizing register metadata. `SOC15_REG_GOLDEN_VALUE()` feeds arrays consumed by `soc15_program_register_sequence()`, and `SOC15_REG_ENTRY()` feeds register allowlists consumed by ASIC read-register callbacks.

## Dependencies
It includes NBIO interface headers and `amdgpu_reg_state.h`, and its macros assume an `adev` symbol in scope with a populated `reg_offset` table. Register field helpers also depend on generated mask/shift names.

## Integration Points
Common SOC15, SOC21, SOC24, and SOC v1 code reuse `soc15_allowed_register_entry` and `SOC15_REG_ENTRY()`. Golden register tables across GFX/NBIO/HDP-style files can use `soc15_reg_golden`. RAS code can use `soc15_ras_field_entry` and `SOC15_RAS_REG_FIELD_VAL()`.

## Risks
Several macros rely on implicit local variable names (`adev`) and generated register naming conventions. A mismatched `hwip`, segment, or instance can silently compute an invalid MMIO offset. Register allowlist entries default `grbm_indexed` to false unless explicitly initialized, so indexed register access requires care.

## Test/Build Signals
Build failures generally appear as missing generated register symbols, incomplete `struct amdgpu_device` visibility, or invalid function declarations. Runtime validation comes indirectly through golden-register programming, register debug reads, and SOC15-family device initialization.
