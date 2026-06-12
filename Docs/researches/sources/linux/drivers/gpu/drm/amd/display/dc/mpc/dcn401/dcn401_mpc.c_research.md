# Research: sources/linux/drivers/gpu/drm/amd/display/dc/mpc/dcn401/dcn401_mpc.c

## Purpose

This file implements the DCN4.01 MPC layer by extending DCN3.2 MCM color management with fast-load 3DLUT controls, explicit LUT populate/mode/read-write operations, movable CM placement, and multiple gamut-remap blocks. It exposes those features through the generic MPC function table while reusing most DCN3/DCN3.2 behavior.

## Important APIs/Data Structures

- `mpc401_update_3dlut_fast_load_select` and `mpc401_get_3dlut_fast_load_status` control and inspect MCM 3DLUT fast-load source/status fields.
- `mpc401_set_movable_cm_location` switches MCM placement before or after the relevant pipeline point.
- `mpc401_populate_lut`, `mpc401_program_lut_mode`, `mpc401_program_lut_read_write_control`, and `mpc401_get_lut_mode` provide generic MCM LUT operations for 1DLUT, shaper, and 3DLUT.
- `mpc_program_gamut_remap`, `mpc401_set_gamut_remap`, `mpc_read_gamut_remap`, and `mpc401_get_gamut_remap` support OGAM gamut remap plus first and second MCM gamut-remap blocks.
- `dcn401_mpc_funcs` binds DCN401-specific hooks while delegating common plane, denorm, CSC, OGAM, DWB, shaper, 3DLUT, and 1DLUT callbacks to earlier implementations.

## Control Flow

Construction stores register metadata, assigns `dcn401_mpc_funcs`, records counts, and initializes MPCCs with `mpc3_init_mpcc`. LUT population is split by `enum MCM_LUT_ID`: 1DLUT uses DCN3.2 post1DLUT helpers, shaper uses DCN3.2 shaper helpers, and 3DLUT writes four tetrahedral tables through DCN3.2 RAM selection/write helpers. Mode programming is separate from population, allowing callers to load a bank and activate it later. Read/write control prepares the selected LUT bank and bit depth before host or fast-load writes.

Gamut remap programming switches on `enum mpcc_gamut_remap_id`. For each supported block it disables on null/bypass input, otherwise selects the proper A/B register set, programs the matrix through `cm_helper_program_color_matrices`, and writes the mode-select field. The set/get wrapper converts between `fixed31_32` temperature matrices and hardware register values and alternates coefficient banks to avoid overwriting the active set.

## Dependencies

The file includes `reg_helper.h`, `dc.h`, `dcn401_mpc.h`, `dcn10/dcn10_cm_common.h`, `basics/conversion.h`, and `mpc.h`. It depends heavily on DCN3.2 helper functions declared in `dcn32_mpc.h`, DCN3 common functions, register helper macros, and color matrix conversion/programming helpers.

## Integration Points

`dcn401_mpc_construct` is used by DCN4.01 resource construction. The new behavior is exposed through function-table slots including `set_movable_cm_location`, `update_3dlut_fast_load_select`, `get_3dlut_fast_load_status`, `populate_lut`, `program_lut_read_write_control`, `program_lut_mode`, and `get_lut_mode`. DCN42 reuses many of these DCN401 hooks for non-RMCM MCM behavior.

## Risks

The generic LUT API separates population and activation, so callers must sequence bank selection, data writes, and mode switching consistently. 3DLUT programming assumes the tetrahedral arrays match the selected LUT size and bit depth. Gamut-remap support uses three similar register groups; selecting the wrong block ID or mode can program the wrong matrix set. Fast-load status is read-only observation here, so underflow handling must be done by callers. The constructor initializes MPCCs with `mpc3_init_mpcc`, preserving 8-bit alpha/gain defaults rather than the DCN42 12-bit defaults.

## Test/Build Signals

Build signals include successful compilation against DCN4.01 register tables that provide the additional MCM gamut and fast-load fields. Runtime checks should cover MCM 1DLUT/shaper/3DLUT bank population and activation, fast-load select/status reporting, all three gamut-remap block IDs, bypass paths, and movable CM location switching. Regression testing should also ensure inherited DCN3/DCN3.2 callbacks still operate through the DCN401 function table.
