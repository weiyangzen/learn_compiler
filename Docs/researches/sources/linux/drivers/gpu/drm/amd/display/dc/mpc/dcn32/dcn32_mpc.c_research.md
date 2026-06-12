# Research: sources/linux/drivers/gpu/drm/amd/display/dc/mpc/dcn32/dcn32_mpc.c

## Purpose

This file implements DCN3.2 MPC color-management extensions on top of the DCN3 MPC base. It adds MCM memory low-power setup, per-MPCC post-blend 1DLUT programming, MCM shaper programming, and per-MPCC MCM 3DLUT programming, then wires those features into the generic MPC function table.

## Important APIs/Data Structures

- `mpc32_mpc_init` delegates to DCN3 init and configures MCM/OGAM memory low-power modes when debug policy enables it.
- `mpc32_power_on_blnd_lut`, `mpc32_configure_post1dlut`, `mpc32_program_post1dlut`, and related helpers manage MCM 1DLUT RAM A/B.
- `mpc32_configure_shaper_lut`, `mpc32_program_shaper`, `mpc32_program_shaper_lut`, and RAM A/B settings helpers manage per-MPCC MCM shaper LUTs.
- `mpc32_power_on_shaper_3dlut`, `mpc32_select_3dlut_ram`, `mpc32_set3dlut_ram10`, `mpc32_set3dlut_ram12`, `mpc32_set_3dlut_mode`, and `mpc32_program_3dlut` manage per-MPCC MCM 3DLUTs.
- `dcn32_mpc_funcs` reuses many DCN3 operations while replacing shaper, 3DLUT, and 1DLUT callbacks with DCN3.2 implementations.

## Control Flow

Construction is done by `dcn32_mpc_construct`, which stores the DC context and register metadata, assigns `dcn32_mpc_funcs`, sets counts, and initializes each MPCC via `mpc3_init_mpcc`. During init, `mpc32_mpc_init` calls `mpc3_mpc_init`, then writes low-power mode fields for MCM shaper, 3DLUT, 1DLUT, and OGAM when the corresponding masks exist.

The 1DLUT path disables the block when `params == NULL`; otherwise it reads the active bank, selects the alternate RAM, powers the memory, configures host write selection, programs RAM A/B transfer-function metadata, writes PWL data, and switches mode/select fields. Shaper and 3DLUT flows follow the same bank-switch model. Shaper writes packed base/delta PWL entries after region metadata. 3DLUT chooses 17x17x17 or 9x9x9 tetrahedral tables, writes four RAM masks, supports 12-bit paired writes or 10-bit 30-bit packed writes, and updates mode/size.

## Dependencies

The file includes `reg_helper.h`, `dcn30/dcn30_mpc.h`, `dcn30/dcn30_cm_common.h`, `dcn32_mpc.h`, `basics/conversion.h`, `dcn10/dcn10_cm_common.h`, and `dc.h`. It reuses DCN3 functions for DWB, denorm, OCSC, OGAM, gamut remap, MPCC initialization, and register-state reads. It relies on `cm_helper_program_gamcor_xfer_func`, `is_rgb_equal`, PWL/tetrahedral parameter layouts, and the MCM register fields declared in `dcn30_mpc.h` and `dcn32_mpc.h`.

## Integration Points

`dcn32_mpc_construct` is called by DCN3.2 resource construction to expose a generic `struct mpc`. Higher display code reaches this file via `program_shaper`, `program_3dlut`, and `program_1dlut` callbacks in `dcn32_mpc_funcs`. DCN401 code reuses many exported `mpc32_*` helper functions to populate LUTs and program MCM 1DLUT/shaper/3DLUT banks.

## Risks

The code assumes MPCC-indexed MCM blocks, unlike DCN3 RMU-indexed shaper/3DLUT blocks, so mixing indices across generations is a major risk. LUT programming assumes valid `params`, `rgb_resulted`, `hw_points_num`, and tetrahedral arrays; no broad validation is performed. Power sequencing contains debugger breaks when memory power status is unexpected. Some comments mark TODOs around movable CM location and low-power disable deferral, indicating incomplete policy integration.

## Test/Build Signals

Compile success requires the MCM fields in `struct dcn30_mpc_registers`, shift, and mask tables to match the ASIC register headers. Runtime signals include clean display bring-up on DCN3.2 hardware, successful post-blend 1DLUT, shaper, and 3DLUT programming, no memory-power debugger traps, and correct behavior when memory low power is toggled. Useful tests exercise null-parameter disable paths, repeated bank swaps, 10-bit and 12-bit 3DLUT writes, and suspend/resume.
