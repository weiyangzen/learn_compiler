# Research: sources/linux/drivers/gpu/drm/amd/include/amd_shared.h

## Purpose

This header defines shared AMDGPU driver constants, chip flags, IP block classifications, power/clock-gating flags, feature masks, and the common IP block function table. It is a central contract between ASIC discovery, device lifecycle management, power management, display debug options, and individual IP block implementations.

## Important APIs/Data Structures

- `AMD_MAX_USEC_TIMEOUT` defines a common one-second timeout value in microseconds.
- `enum amd_chip_flags` and `enum amd_apu_flags` encode ASIC identity modifiers such as mobility, APU, PowerXpress, experimental support, and specific APU families.
- `enum amd_ip_block_type` classifies IP blocks including common, GMC, IH, SMC, PSP, DCE, GFX, SDMA, UVD, VCE, ACP, VCN, MES, JPEG, VPE, UMSCH_MM, ISP, and RAS.
- `enum amd_clockgating_state` and `enum amd_powergating_state` define gate/ungate requests.
- `AMD_CG_SUPPORT_*` and `AMD_PG_SUPPORT_*` bit masks describe supported clock-gating and power-gating features.
- `enum PP_FEATURE_MASK`, `enum DC_FEATURE_MASK`, and `enum DC_DEBUG_MASK` define module-parameter/debug masks for power and display behavior.
- `struct amd_ip_funcs` is the lifecycle operations table for each `struct amdgpu_ip_block`.

## Control Flow

- There is no executable logic, but `struct amd_ip_funcs` defines the orderable hook surface that device code calls during initialization, suspend/resume, reset, clock-gating, power-gating, state dump, and teardown.
- GPU initialization code collects IP blocks for the ASIC and walks their `amd_ip_funcs` hooks through phases such as early init, software init, hardware init, late init, suspend/resume, reset, and fini.
- Feature/debug masks alter downstream control flow in power-management and display subsystems by enabling or disabling optional paths.

## Dependencies

- Includes `<drm/amd_asic_type.h>` for ASIC type information and `<drm/drm_print.h>` for `struct drm_printer`.
- Forward declares `struct amdgpu_ip_block` and `enum amd_dpm_forced_level`.
- Consumers must define the actual `struct amdgpu_ip_block` and implement the function pointers in IP-specific files.

## Integration Points

- ASIC description files use `enum amd_ip_block_type` and `struct amd_ip_funcs` to register the GPU's block list with core AMDGPU device management.
- Runtime PM, reset, suspend/resume, and debug dump code call the hooks through the shared function table.
- Module parameters such as `amdgpu.ppfeaturemask`, DC feature masks, and DC debug masks map user/admin configuration into the bit definitions in this file.
- Clock-gating and power-gating support flags are consumed by IP implementations and reporting paths to advertise and apply power-saving features.

## Risks

- `struct amd_ip_funcs` is a broad ABI inside the driver; changing hook semantics can affect many IP block implementations.
- Feature-mask values are user-visible through module parameters and debug behavior, so renumbering bits would break existing configurations.
- Clock-gating uses 64-bit flags while power-gating uses 32-bit-style shifts; new flags must stay within the intended storage width of consumers.
- Some hooks are documented as optional, so callers must continue to tolerate `NULL` function pointers where appropriate.

## Test/Build Signals

- Build signal: all IP block implementations should compile against the `amd_ip_funcs` signature set.
- Runtime signal: GPU bring-up should call IP hooks in the expected sequence and report idle/reset/power-gating status consistently.
- Configuration signal: setting `amdgpu.ppfeaturemask` or DC debug masks should produce observable feature enable/disable behavior in the relevant subsystem.
- Failure signal: missing or mismatched hook implementations usually surface as init failures, suspend/resume failures, reset failures, or absent debug dumps.
