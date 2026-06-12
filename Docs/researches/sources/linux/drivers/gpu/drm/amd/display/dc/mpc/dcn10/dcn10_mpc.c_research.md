# Research: sources/linux/drivers/gpu/drm/amd/display/dc/mpc/dcn10/dcn10_mpc.c

## Purpose
Implements DCN1.0 MPC plane composition control, including MPCC tree insertion/removal, blending, stereo mix, background color, mux initialization, hardware state reconstruction, cursor locking, and constructor setup.

## Important APIs/Data Structures
- `mpc1_insert_plane()` and `mpc1_remove_mpcc()` maintain `struct mpc_tree` and MPCC linked-list state.
- `mpc1_set_bg_color()`, `mpc1_update_stereo_mix()`, and internal `mpc1_update_blending()` program composition controls.
- `mpc1_mpc_init()`, `mpc1_mpc_init_single_inst()`, and `mpc1_init_mpcc_list_from_hw()` reset or reconstruct MPCC state.
- `mpc1_read_mpcc_state()`, `mpc1_cursor_lock()`, and `mpc1_get_mpc_out_mux()` expose hardware state helpers.
- `dcn10_mpc_construct()` installs the DCN10 `mpc_funcs` table.

## Control Flow
Plane insertion validates MPCC availability, links the new MPCC above a target or at the bottom, programs top/bottom selectors and OPP muxes, updates blending and optional stereo state, and marks the MPCC in use. Removal finds the MPCC in the tree, relinks neighboring nodes, disables mux fields for the removed MPCC, and clears in-memory state. Initialization disconnects all muxes and reinitializes MPCC structs. Hardware reconstruction reads mux/top/bottom/OPP registers and rebuilds the in-memory linked list.

## Dependencies
- Includes `reg_helper.h` and `dcn10_mpc.h`.
- Uses `struct mpc`, `struct mpc_tree`, `struct mpcc`, `struct mpcc_blnd_cfg`, `struct mpcc_sm_cfg`, and register helper macros.

## Integration Points
- Provides the base `mpc_funcs` implementation for DCN1.0 and a foundation reused by later MPC generations.
- Called by resource and plane-programming code when composing DPP planes into OPP outputs.
- In-memory MPCC state must stay synchronized with hardware mux registers.

## Risks
- MPCC lists can become corrupt if callers insert/remove out of order; the code asserts against circular bottom links but still depends on correct caller state.
- `mpcc_in_use_mask` and hardware mux state must remain aligned across resume and reinitialization.
- Background color is written to the bottommost MPCC, so incorrect tree linkage can program the wrong layer.

## Test/Build Signals
- No unit tests are present.
- Build validates register tables and function-table signatures.
- Runtime signals include correct plane blending order, OPP mux selection, MPCC idle assertions, and resume reconstruction behavior.
