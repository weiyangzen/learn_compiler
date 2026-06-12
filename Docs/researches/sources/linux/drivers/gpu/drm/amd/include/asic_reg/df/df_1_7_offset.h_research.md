# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/df/df_1_7_offset.h

## Purpose

This header defines DF 1.7 register offsets and register-base indices for a small Data Fabric access/control surface. It maps symbolic register names to numeric offsets used by AMDGPU register access code.

## Important APIs/Data Structures

- `_df_1_7_OFFSET_HEADER` is the include guard.
- `mmFabricConfigAccessControl` is offset `0x0410` with base index `0`.
- `mmDF_PIE_AON0_DfGlobalClkGater` is offset `0x00fc` with base index `0`.
- `mmDF_CS_AON0_DramBaseAddress0` is offset `0x0044` with base index `0`.
- `mmDF_CS_AON0_CoherentSlaveModeCtrlA0` is offset `0x0214` with base index `0`.
- Each register has a companion `_BASE_IDX` macro, following the generated AMD register header convention.

## Control Flow

There is no executable control flow. The header is a compile-time table encoded as preprocessor macros, gated only by the include guard.

## Dependencies

The file has no direct includes. It is designed to be used with DF 1.7 field metadata from `df_1_7_sh_mask.h` and the default macro from `df_1_7_default.h`.

## Integration Points

AMDGPU code can pass these `mm...` symbols to register read/write helpers that expect offset and base-index constants. The register set integrates with Data Fabric indirect/config access, global clock gating, DRAM base address decoding, and coherent slave mode control paths.

## Risks

- Offsets are hardware-revision-specific; using this header for the wrong ASIC generation can target the wrong register.
- All base indices are `0`, so callers that assume other index spaces must select a different revision header.
- The header provides addresses only; callers must combine it with the correct sh/mask macros to avoid writing incorrect bit positions.

## Test/Build Signals

Compilation validates macro visibility but not hardware correctness. Practical signals are successful AMDGPU builds for DF 1.7 targets and smoke tests that read expected registers through the selected base index without invalid register access warnings.
