# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/soc15_common.h

## Purpose
`soc15_common.h` centralizes SOC15-style register address calculation and register access macros for MMIO, RLC-mediated access, SR-IOV register access, extended SMN access, waits, and MCA 64-bit registers.

## Important APIs/Data Structures
The main APIs are macros: `SOC15_REG_OFFSET()`, `RREG32_SOC15()`, `WREG32_SOC15()`, `RREG32_SOC15_NO_KIQ()`, `WREG32_SOC15_RLC()`, `WREG32_SOC15_RLC_SHADOW()`, `SOC15_WAIT_ON_RREG()`, `RREG32_SOC15_EXT()`, `WREG32_SOC15_EXT()`, `RREG64_MCA()`, and `WREG64_MCA()`. `GET_INST()` and `GET_MASK()` translate logical IP instances through `adev->ip_map` when available.

## Control Flow
Most macros compute `adev->reg_offset[hwip][inst][base_idx] + reg` and delegate to low-level `RREG32`/`WREG32` operations. The private `__RREG32_SOC15_RLC__` and `__WREG32_SOC15_RLC__` macros branch to SR-IOV RLCG access when the device is a VF with RLCG register access support; otherwise they use direct MMIO. Some RLC shadow macros perform scratch-register handshakes and polling under full-access SR-IOV.

## Dependencies
The header requires `adev` in scope and assumes AMDGPU register helpers, SR-IOV helpers, generated register base-index macros, `amdgpu_reg_get_smn_base64()`, and PCIe extended accessors are available from included compilation units.

## Integration Points
All SOC15-derived C files in this work item use these macros for GC, MP, NBIO, SDMA, UVD, and interrupt register access. The macros are also the bridge between hardware-specific generated register headers and generic AMDGPU device code.

## Risks
These macros hide side effects and implicit dependencies. Incorrect instance mapping or use of a direct macro where RLC/NO_KIQ access is required can break SR-IOV, KIQ, or reset paths. Poll loops in `WREG32_RLC_EX()` can time out at runtime and only log errors. The `ext` parameter in the EXT macros is not used directly; callers must rely on `amdgpu_reg_get_smn_base64()`.

## Test/Build Signals
Builds validate macro expansion against generated register names and available AMDGPU accessors. Runtime signals include correct register reads in VF/full-access modes, no RLCG timeout messages, and successful waits through `SOC15_WAIT_ON_RREG()`.
