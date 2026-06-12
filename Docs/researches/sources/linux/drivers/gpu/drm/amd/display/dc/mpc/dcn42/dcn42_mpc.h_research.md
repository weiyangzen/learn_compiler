# Research: sources/linux/drivers/gpu/drm/amd/display/dc/mpc/dcn42/dcn42_mpc.h

## Purpose
This header defines the DCN 4.2 MPC/MPCC register contract and public entry points for the AMD display Multi-Plane Compositor. It extends the DCN 4.0.1 MPC layer and exposes DCN42-specific masks, shifts, registers, structures, and function prototypes for MPCC blending, output color management, RMCM shaper/3D LUT programming, and fast-load control.

## Important APIs/Data Structures
- `TO_DCN42_MPC()` converts a base `struct mpc` pointer to `struct dcn42_mpc`.
- `MPC_COMMON_MASK_SH_LIST_DCN42()` is the central field list for MPCC selection, blending, background color, denorm, gamut remap, OGAM, MCM, RMCM shaper, 1D LUT, 3D LUT, fast load, and memory power fields.
- `MPC_RMCM_REG_LIST_DCN42()` and `MPC_REG_LIST_DCN42()` enumerate register offsets needed by generated hardware tables.
- `MPC_REG_FIELD_LIST_DCN42(type)` and `MPC_REG_VARIABLE_LIST_DCN42` define the shift/mask/register storage shape.
- `struct dcn42_mpc_shift`, `struct dcn42_mpc_mask`, and `struct dcn42_mpc_registers` carry generated register metadata.
- `struct dcn42_mpc` embeds `struct mpc base` and stores pointers to the DCN42 register, shift, and mask tables.
- Public functions include `dcn42_mpc_construct()`, `mpc42_init_mpcc()`, `mpc42_program_rmcm_shaper_lut*()`, `mpc42_configure_rmcm_shaper_lut()`, `mpc42_power_on_rmcm_shaper_3dlut()`, `mpc42_enable_3dlut_fl()`, `mpc42_update_3dlut_fast_load_select()`, `mpc42_populate_rmcm_lut()`, `mpc42_program_rmcm_lut_read_write_control()`, `mpc42_program_lut_mode()`, `mpc42_program_rmcm_3dlut_size()`, `mpc42_program_rmcm_3dlut_fast_load_bias_scale()`, `mpc42_program_rmcm_bit_depth()`, `mpc42_set_fl_config()`, `mpc42_read_mpcc_state()`, and `mpc42_update_blending()`.

## Control Flow
The file is declarative: construction code elsewhere receives register tables matching these macros, casts a base MPC to `dcn42_mpc`, and then uses the function prototypes to program hardware registers through generated shift/mask metadata. The expected runtime flow is MPCC initialization, MPCC blend/output selection setup, optional RMCM shaper and LUT programming, 3D LUT power/fast-load setup, then state readback or blend updates during pipe programming.

## Dependencies
This header includes `dcn401/dcn401_mpc.h`, so it depends on the DCN401 MPC base definitions, common `struct mpc`, `struct mpcc`, color/LUT parameter types, and kernel `container_of`. Register list macros depend on AMD display register-generation helpers such as `SF`, `SRI`, and `SR` provided by surrounding include context.

## Integration Points
The hardware resource factory for DCN42 should instantiate `struct dcn42_mpc` with DCN42 register tables and call `dcn42_mpc_construct()`. Higher display pipe code reaches the implementation through MPC function tables and uses these APIs for MPCC allocation/blending and color pipeline programming. The RMCM and fast-load prototypes integrate with color management paths that upload shaper LUTs, 3D LUTs, LUT read/write controls, bit-depth settings, and fast-load bias/scale.

## Risks
The macro field list is large and hardware-sensitive; missing or misordered fields can silently corrupt generated shift/mask tables. Many fields are current-state or double-buffered controls, so incorrect sequencing may produce stale state reads, underflow, or visible color/blending artifacts. Fast-load and memory-power fields need careful synchronization with LUT upload state. Because this header inherits DCN401 types while adding DCN42-specific fields, ABI-compatible casting of register tables is a key risk.

## Test/Build Signals
Build coverage should come from compiling the AMD DC display driver with DCN42 support and generated register headers. Useful runtime signals include successful modesets, MPCC state readback, color-management tests that exercise RMCM shaper/3D LUT programming, and absence of underflow or fast-load errors in display logs.
