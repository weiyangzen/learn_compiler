# Research: sources/linux/drivers/gpu/drm/amd/display/dc/inc/hw/mpc.h

## Purpose
Defines the Multiple Pipe/Plane Combiner interface, which blends DPP outputs into OPP/DWB outputs and applies post-blend color management including CSC, 1D LUT, shaper, and 3D LUT/RMCM programming.

## Important APIs/Data Structures
Key limits are `MAX_MPCC`, `MAX_OPP`, and `MAX_DWB`. `mpcc_blnd_cfg`, `mpcc_sm_cfg`, `mpcc`, and `mpc_tree` model blending nodes and output trees. `mpc_grph_gamut_adjustment`, `mpc_rmcm_regs`, `mpcc_state`, and `dcn_mpc_reg_state` support color/debug state. `mpc_funcs` exposes tree insertion/removal, MPCC init/read/idle waits, blending updates, denorm/CSC/gamma, DWB muxing, rate control, gamut remap, RMU acquisition/release, LUT programming, background color, memory low power, and RMCM sequential programming callbacks.

## Control Flow
Composition builds an `mpc_tree` by inserting DPP-backed MPCC nodes, updates blending and stereo config, routes the result to OPP or DWB, and programs post-blend color as needed. Removal waits for idle and disconnects muxes.

## Dependencies
Includes `dc_hw_types.h`, `hw_shared.h`, `transform.h`, and `dc_types.h`.

## Integration Points
Resource topology code maps DPP/OPP pipes onto MPC trees; OPP consumes the MPC output, and DWB can be muxed from MPCC output.

## Risks
Incorrect tree order or stale MPCC IDs can blend layers wrongly or hang waiting for idle. LUT/RMU state is banked and power-managed, making sequencing important.

## Test/Build Signals
Runtime signals include multi-plane blending, ODM/MPC slicing, DWB mux, color LUT correctness, and underflow/debug register reads.
