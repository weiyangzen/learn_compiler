# Research: sources/linux/drivers/gpu/drm/amd/display/dc/mpc/dcn20/dcn20_mpc.c

## Purpose
Implements DCN2.0 MPC extensions for richer blending, output denormalization, output color-space conversion, output gamma LUT programming, MPCC idle handling, state reads, and construction while reusing DCN10 tree-management helpers.

## Important APIs/Data Structures
- `mpc2_update_blending()` adds background BPC and top/bottom gain programming.
- `mpc2_set_denorm()` and `mpc2_set_denorm_clamp()` program output denorm mode and clamps.
- `mpc2_set_output_csc()` and `mpc2_set_ocsc_default()` program double-buffered output CSC matrices.
- `mpc2_set_output_gamma()` programs OGAM LUT RAM A/B and PWL entries.
- `mpc2_assert_idle_mpcc()`, `mpc2_assert_mpcc_idle_before_connect()`, and `mpc2_read_mpcc_state()` add DCN2.0 state checks.
- `dcn20_mpc_construct()` installs the DCN20 `mpc_funcs` table.

## Control Flow
Blending writes expanded MPCC control and gain registers. Denorm selects a hardware mode from output color depth and programs clamp registers. CSC programming chooses the inactive coefficient bank based on current hardware status, programs matrix registers, then switches the active mode. Gamma programming powers OGAM memory, selects the inactive RAM, writes transfer-function region registers and LUT entries, applies a DCN20 workaround when needed, then switches OGAM mode. Construction initializes MPCC defaults with DCN2.0 gain fields and installs a function table that reuses DCN10 insertion/removal/init helpers.

## Dependencies
- Includes `dcn20_mpc.h`, `reg_helper.h`, `dc.h`, `mem_input.h`, and `dcn10/dcn10_cm_common.h`.
- Uses color-matrix and transfer-function helpers such as `cm_helper_program_color_matrices()` and `cm_helper_program_xfer_func()`.
- Reuses DCN10 helpers like `mpc1_insert_plane()`, `mpc1_remove_mpcc()`, `mpc1_mpc_init()`, and `mpc1_get_mpc_out_mux()`.

## Integration Points
- Provides the MPC function table used by DCN2.0 resource initialization.
- Connects plane composition with color-management state for OPP outputs and MPCC output gamma.
- Workaround flags and debug bypass settings come from `dc->work_arounds` and `dc->debug`.

## Risks
- CSC and OGAM bank switching depend on reading current hardware state correctly; wrong bank selection can produce visible color glitches.
- Gamma programming uses queued register sequences and waits, so sequencing errors can affect frame-boundary updates.
- Workaround `dedcn20_305_wa` assumes OTG locking conditions described in comments.
- Reused DCN10 tree operations must remain compatible with DCN20 MPCC state.

## Test/Build Signals
- No unit tests are present.
- Build coverage validates DCN20 register definitions, color helper APIs, and function-table compatibility.
- Runtime validation includes correct blending order, color depth/CSC/gamma output, MPCC idle assertions, and absence of color-management bypass regressions.
