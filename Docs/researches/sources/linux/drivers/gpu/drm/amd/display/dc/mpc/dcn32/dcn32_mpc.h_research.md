# Research: sources/linux/drivers/gpu/drm/amd/display/dc/mpc/dcn32/dcn32_mpc.h

## Purpose

This header defines the DCN3.2 MPC register and API extensions for MCM color-management blocks. It layers movable color-management placement, MCM shaper, MCM 3DLUT, MCM 1DLUT, and MCM memory-power registers over the DCN3 MPC definitions and declares the DCN3.2 constructor and helper APIs implemented in `dcn32_mpc.c`.

## Important APIs/Data Structures

- `TO_DCN32_MPC()` is present for a `struct dcn32_mpc` cast pattern, although the implementation uses `struct dcn30_mpc` storage.
- `MPC_REG_LIST_DCN3_2` enumerates all DCN3.2 per-MPCC MCM registers, including shaper RAM A/B region registers, 3DLUT registers, 1DLUT RAM A/B registers, movable CM location, and memory power control.
- `MPC_COMMON_MASK_SH_LIST_DCN32` defines field mappings for DCN3.2 MCM 3DLUT, shaper, 1DLUT, movable CM, memory power, inherited OGAM, DWB, denorm, and gamut fields.
- `struct dcn32_mpc_registers` expands the DCN3 and DCN3.2 register-variable lists.
- Public APIs include `dcn32_mpc_construct`, `mpc32_mpc_init`, `mpc32_program_3dlut`, `mpc32_program_post1dlut`, `mpc32_program_shaper`, and lower-level helpers for 1DLUT, shaper, 3DLUT RAM selection/writes, and memory power.

## Control Flow

The header supplies declarations and register macros consumed by ASIC-specific register table construction and by `dcn32_mpc.c`. At runtime, the constructor binds these register tables to a `struct dcn30_mpc` object and exposes callbacks that program MCM 1DLUT/shaper/3DLUT blocks. The helper API is intentionally granular: later code can separately power memories, select banks, program region settings, stream LUT data, and finally enable a LUT mode.

## Dependencies

This file includes both `dcn20/dcn20_mpc.h` and `dcn30/dcn30_mpc.h`, inheriting the DCN2/DCN3 MPC structure model and shared API types. It depends on register macro definitions from the generated register include context and on shared Display Core types such as `struct tetrahedral_params`, `struct pwl_params`, `struct pwl_result_data`, `struct dc_rgb`, `enum dc_lut_mode`, and `struct dc_context`.

## Integration Points

`dcn32_mpc.c` implements the declarations. `dcn401_mpc.c` calls many `mpc32_*` helpers directly to populate LUT banks through newer color-management APIs. Later generation headers and implementations build on the same MCM register field names where the hardware remains compatible.

## Risks

The register macro is large and repetitive, with separate RAM A/RAM B field families; transcription errors can affect only one bank and be hard to diagnose. The header mixes inherited DCN3 and DCN3.2 fields in common `dcn30_mpc` structures, so ASIC table construction must include the proper superset. `TO_DCN32_MPC` references a `struct dcn32_mpc` type that is not defined in this file, which is harmless if unused but risky if copied into new code without checking the implementation pattern.

## Test/Build Signals

The main build signal is successful compilation of DCN3.2 register initializers and `dcn32_mpc.c` against generated ASIC headers. Missing shift/mask/register fields surface as struct member errors. Runtime validation should cover banked 1DLUT, shaper, 3DLUT, memory power, and movable CM location fields on DCN3.2 hardware or emulation.
