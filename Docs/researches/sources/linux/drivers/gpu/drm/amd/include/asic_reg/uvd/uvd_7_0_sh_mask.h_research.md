# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/uvd/uvd_7_0_sh_mask.h

## Purpose

This generated-style header defines bit shifts and masks for UVD 7.0 register fields in the AMDGPU ASIC register tree. It is the field-layout companion to an offset/address header for the same block: driver code uses register address macros to select a UVD register and these `__SHIFT`/`_MASK` macros to pack, update, or decode fields.

The file covers UVD power-gating, dynamic power gating ring-buffer control, JPEG/UDEC address configuration, GPCOM command/data registers, clock gating, LMI/cache BAR fields, ring-buffer pointers, semaphores, MPC mux/ALU controls, VCPU cache controls, reset/status, and firmware-authentication status fields.

## Important APIs/Data Structures

- Header guard: `_uvd_7_0_SH_MASK_HEADER`.
- The exported API is a large macro table. There are no functions or structs.
- Every field is represented by a pair such as `UVD_POWER_STATUS__UVD_PG_EN__SHIFT` and `UVD_POWER_STATUS__UVD_PG_EN_MASK`.
- Address-block comments group the field tables into `uvd0_uvd_pg_dec`, `uvd0_uvdnpdec`, and `uvd0_uvddec`.
- Power and DPG fields include `UVD_POWER_STATUS`, `UVD_DPG_RBC_RB_CNTL`, DPG RB base/pointer registers, and `UVD_DPG_VCPU_CACHE_OFFSET0`.
- Decode/JPEG memory layout fields include repeated address-configuration layouts for `UVD_JPEG_ADDR_CONFIG`, `UVD_UDEC_ADDR_CONFIG`, `UVD_UDEC_DB_ADDR_CONFIG`, and `UVD_UDEC_DBW_ADDR_CONFIG`.
- Ring-buffer fields cover primary, secondary, third, JRBC, RBC, and DPG variants. Base-low fields are 64-byte aligned with shift `0x6`; read/write pointers and sizes generally use mask `0x007FFFF0L` and shift `0x4`.
- Control/status fields include `UVD_STATUS`, `UVD_SOFT_RESET`, `UVD_MASTINT_EN`, semaphore timeout controls, context IDs, and `UVD_FW_STATUS`.

## Control Flow

The header has no runtime control flow. It contributes constants that AMDGPU code can combine with register read/modify/write helpers. The effective runtime flow is determined by consumers: power management code programs DPG and clock-gating fields, ring-buffer setup code programs base/size/pointer fields, interrupt/firmware code checks status fields, and decode/JPEG submission code uses command and semaphore fields.

## Dependencies

This file has no includes. It depends on naming and bit-layout consistency with the UVD 7.0 register offset/default headers and with AMDGPU register helper conventions that expect `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` names.

It also implicitly depends on hardware documentation: most fields are raw hardware encodings with no type checking, so the correctness contract is the generated macro value.

## Integration Points

The macros integrate with AMDGPU UVD/VCN-era video decode bring-up, firmware loading, command submission, ring-buffer polling, interrupt enable/status handling, power gating, and clock gating. The `GPCOM` command/data fields form a software-to-VCPU communication surface. `UVD_FW_STATUS` integrates with firmware validation/status checks, including busy, done, pass, fail, and invalid input indicators. The repeated address-configuration masks mirror display/memory tiling metadata shared with memory-controller setup.

## Risks

- A wrong shift or mask compiles cleanly but can corrupt unrelated hardware fields during read/modify/write.
- Several register families use similar names with different scopes, such as DPG RBC versus regular RBC/JRBC rings; consumers must pair these masks with the matching offset header entry.
- The many address-configuration fields are repeated across JPEG and UDEC blocks. Mechanical edits can accidentally update one table but not the others.
- Ring-buffer masks encode alignment and size assumptions. Passing unaligned addresses or using the wrong pointer mask can break command submission in ways that look like firmware hangs.
- Status and reset bits share registers with control fields. Broad writes that do not preserve unrelated bits can trigger resets or clear status unexpectedly.

## Test/Build Signals

The compile-time signal is successful inclusion by AMDGPU UVD/VCN code using these macro names. Runtime signals include successful UVD firmware authentication, VCPU cache setup, ring-buffer initialization, decode/JPEG submission, interrupt delivery, semaphore timeout behavior, and register dumps showing field values masked and shifted into the expected bit positions.
