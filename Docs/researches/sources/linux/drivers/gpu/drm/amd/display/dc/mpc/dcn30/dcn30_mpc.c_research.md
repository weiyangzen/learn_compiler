# Research: sources/linux/drivers/gpu/drm/amd/display/dc/mpc/dcn30/dcn30_mpc.c

## Purpose

This file implements the DCN3 MPC behavior behind the generic `struct mpc_funcs` interface. It initializes MPC/MPCC state, controls DWB and MPC output muxes, programs OGAM, denorm, output CSC, gamut remap, RMU shaper LUTs, RMU 3D LUTs, and exposes state-reading helpers for diagnostics.

## Important APIs/Data Structures

- `mpc3_mpc_init` and `mpc3_mpc_init_single_inst` extend DCN1 initialization and disable MPC output rate/flow control.
- `mpc3_set_output_gamma`, `mpc3_power_on_ogam_lut`, `mpc3_get_ogam_current`, and helper routines program banked MPCC OGAM RAM A/B LUTs.
- `mpc3_program_shaper`, `mpc3_program_3dlut`, `mpcc3_acquire_rmu`, and `mpcc3_release_rmu` manage RMU-connected post-blend shaper/3DLUT resources.
- `mpc3_set_gamut_remap` and `mpc3_get_gamut_remap` convert fixed-point matrices to/from hardware register values and alternate between coefficient sets.
- `mpc3_set_output_csc`, `mpc3_set_ocsc_default`, `mpc3_set_denorm`, and `mpc3_set_denorm_clamp` program output-side color conversion and bit-depth normalization.
- `dcn30_mpc_funcs` binds these routines into the shared MPC interface, and `dcn30_mpc_construct` initializes the object.

## Control Flow

Construction stores the DC context and register metadata, assigns `dcn30_mpc_funcs`, clears the MPCC use mask, records MPCC/RMU counts, and initializes each `mpcc` with `mpc3_init_mpcc`. Initialization delegates to `mpc1_mpc_init`, then disables MPC output rate/flow control on present mux registers. Gamma and LUT programming use double-buffering: read the current hardware bank, choose the alternate bank, power the backing memory if needed, configure host write selection and LUT index, program region registers and PWL entries, then select the new active bank.

RMU shaper and 3DLUT flows are similar but operate through `MPC_RMU_CONTROL` muxes and `SHAPER_*`/`RMU_3DLUT_*` registers. `mpcc3_acquire_rmu` checks whether an RMU is already attached to the MPCC or idle (`0xf`), then muxes it to the requested MPCC. 3DLUT programming selects 17x17x17 or 9x9x9 tetrahedral tables, chooses 10-bit packed or 12-bit paired writes, writes four LUT RAM masks, and finally updates mode/size. Gamut remap and OCSC programming select coefficient set A/B, program matrices through color-matrix helpers, and switch the active mode.

## Dependencies

The file includes `reg_helper.h`, `dcn30_mpc.h`, `dcn30/dcn30_cm_common.h`, `basics/conversion.h`, `dcn10/dcn10_cm_common.h`, and `dc.h`. It depends on register access macros such as `REG_SET`, `REG_UPDATE`, `REG_GET`, and `REG_WAIT`; color helpers such as `cm_helper_program_gamcor_xfer_func`, `cm_helper_program_color_matrices`, `cm_helper_read_color_matrices`, `find_color_matrix`, `convert_float_matrix`, and `convert_hw_matrix`; and inherited MPC primitives from DCN1/DCN2 such as `mpc1_insert_plane`, `mpc2_update_blending`, and idle assertions.

## Integration Points

`dcn30_mpc_construct` is the entry used by ASIC resource construction to create a DCN3 MPC object. The generic display pipeline calls the function pointers in `dcn30_mpc_funcs` rather than directly calling most `mpc3_*` functions. DCN3.2 and later implementations reuse many functions from this file, especially DWB muxing, denorm, OCSC, OGAM, gamut remap, register state reads, and common MPCC initialization.

## Risks

Most functions assume valid MPCC, OPP, DWB, and RMU indices; incorrect topology inputs can index register arrays out of range. RMU support only explicitly handles RMU 0 and 1 in several paths, with a TODO for a third RMU. LUT programming assumes PWL and tetrahedral parameter arrays are correctly populated and sized. Power-control functions use debug breaks if memory does not power up, so sequencing or low-power bit mismatches can surface as debugger traps. Several modes are encoded as small hardware constants, making accidental enum/value drift risky.

## Test/Build Signals

Build signals include successful compilation of DCN3 Display Core with generated register tables matching `dcn30_mpc.h`. Runtime signals include correct display initialization, DWB mux idle/status behavior, color pipeline validation for OGAM/shaper/3DLUT/gamut/OCSC, and no `BREAK_TO_DEBUGGER()` hits during LUT memory power transitions. Useful smoke coverage is exercising gamma updates, gamut-temperature adjustments, 3DLUT enable/disable, RMU acquire/release, and display suspend/resume with MPC memory low power enabled.
