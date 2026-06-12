# Research: sources/linux/drivers/gpu/drm/amd/display/dc/hwss/dcn42/dcn42_hwseq.h

## Purpose
This header declares the DCN 4.2-specific hardware sequencer functions implemented in `dcn42_hwseq.c`. It exposes the parts of DCN 4.2 behavior that differ from or extend the reused DCN 4.01 sequencer.

## Important APIs/Data Structures
The declared APIs cover initialization (`dcn42_init_hw`), MPCC and color management (`dcn42_update_mpcc`, `dcn42_program_cm_hist`, `dcn42_set_mcm_luts`, `dcn42_program_rmcm_luts`), hardware release (`dcn42_hardware_release`), bandwidth wrappers (`dcn42_prepare_bandwidth`, `dcn42_optimize_bandwidth`), driver power-gating calculations and actions (`dcn42_calc_blocks_to_gate`, `dcn42_calc_blocks_to_ungate`, `dcn42_hw_block_power_down`, `dcn42_hw_block_power_up`, `dcn42_root_clock_control`), DMUB locks (`dcn42_dmub_hw_control_lock`, `dcn42_dmub_hw_control_lock_fast`), stereo setup (`dcn42_setup_stereo`), and boot power-down (`dcn42_power_down_on_boot`).

Key referenced data structures include `struct dc`, `struct dc_state`, `struct pipe_ctx`, `struct dc_plane_state`, `struct dc_plane_cm`, `struct hubp`, `struct mpc`, `struct pg_block_update`, and `union block_sequence_params`.

## Control Flow
This header contains declarations only. Its include guard protects against repeated inclusion, and it includes `dc.h` plus `hw_sequencer_private.h` so the prototypes have the necessary type context.

## Dependencies
The header depends on DC core types and private hardware sequencer declarations. Consumers also need the definitions of plane, pipe, HUBP, MPC, and power-gating update structures from the included DC headers or their transitive dependencies.

## Integration Points
`dcn42_init.c` is the primary consumer and installs these functions into public and private hardware sequencer tables. `dcn42_hwseq.c` uses the same header as its local interface contract. The declarations also allow shared HWSS code to call DCN42-specific power-gating and lock helpers where those hooks are present in `dc->hwss`.

## Risks
Prototype drift between this header and `dcn42_hwseq.c` will break compilation. Because the functions are assigned into generic callback tables, return types and parameter order must remain aligned with `struct hw_sequencer_funcs` and `struct hwseq_private_funcs`. The header exposes DCN42 power-gating controls; callers must provide fully initialized `pg_block_update` masks.

## Test/Build Signals
Successful compilation of `dcn42_hwseq.c` and `dcn42_init.c` validates symbol declarations and callback compatibility. Link-time success confirms implementation availability. Runtime exercise comes from DCN42 initialization, color management, bandwidth, PG, DMUB lock, stereo, and boot power-down paths.
