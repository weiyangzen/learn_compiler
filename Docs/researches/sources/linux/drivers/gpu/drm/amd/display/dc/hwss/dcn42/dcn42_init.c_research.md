# Research: sources/linux/drivers/gpu/drm/amd/display/dc/hwss/dcn42/dcn42_init.c

## Purpose
This file installs the DCN 4.2 hardware sequencer callback tables. It composes DCN42-specific functions with inherited DCN401, DCN35, DCN32, DCN31, DCN30, DCN21, DCN20, DCN10, DCN314, and DCE110 helpers.

## Important APIs/Data Structures
The exported API is `dcn42_hw_sequencer_init_functions(struct dc *dc)`, which assigns `dc->hwss = dcn42_funcs` and `dc->hwseq->funcs = dcn42_private_funcs`. The key data structures are `static const struct hw_sequencer_funcs dcn42_funcs` and `static const struct hwseq_private_funcs dcn42_private_funcs`.

DCN42-specific public callbacks include `init_hw = dcn42_init_hw`, `power_down_on_boot = dcn42_power_down_on_boot`, `prepare_bandwidth = dcn42_prepare_bandwidth`, `optimize_bandwidth = dcn42_optimize_bandwidth`, `setup_stereo = dcn42_setup_stereo`, `hardware_release = dcn42_hardware_release`, `dmub_hw_control_lock = dcn42_dmub_hw_control_lock`, `dmub_hw_control_lock_fast = dcn42_dmub_hw_control_lock_fast`, and driver PG hooks `hw_block_power_up`, `hw_block_power_down`, `root_clock_control`, `calc_blocks_to_gate`, and `calc_blocks_to_ungate`.

The table reuses many DCN401 callbacks for stream enable, unblank, front-end programming, cursor positioning, link output disable, FAMS2 config, update bandwidth, DCC meta propagation, pipe change detection, and outstanding updates. Private DCN42 choices include `update_mpcc = dcn42_update_mpcc`, `set_mcm_luts = dcn42_set_mcm_luts`, `program_cm_hist = dcn42_program_cm_hist`, and inherited DCN35/DCN314 private root-clock and FIFO helpers.

## Control Flow
The only executable flow is the initializer: when called, it copies the static public table into `dc->hwss`, copies the private table into `dc->hwseq->funcs`, and returns. All later display control flow is indirect through these function pointers. The table is therefore the dispatch map deciding where DCN42 behaves like DCN401 and where DCN42 overrides behavior.

## Dependencies
The file includes hardware sequence headers for DCE110 and DCN10/20/21/30/31/32/314/35, plus `dcn401/dcn401_hwseq.h`, `dcn42/dcn42_hwseq.h`, and `dcn42_init.h`. These provide all callback symbols referenced in the two tables. It depends on the generic callback structure layouts matching the assigned functions.

## Integration Points
This file is the generation-selection bridge for DCN42 resource initialization. Public DC callbacks use `dc->hwss`; private HWSS code uses `dc->hwseq->funcs`. The driver PG entries integrate DCN42's block power and root-clock management into bandwidth prepare/optimize flow. Reused DCN401 entries integrate shared DCN4 pipe programming and stream/link behavior while DCN42-specific entries cover PG, RMCM, MPCC, and locks.

## Risks
Incorrect table composition can route DCN42 hardware through an incompatible inherited helper or omit a required generation-specific hook. The public table does not install several DCN401 sequence callbacks that DCN401 has, such as public `disable_plane_sequence`, `enable_plane_sequence`, `update_dchubp_dpp_sequence`, `post_unlock_reset_opp_sequence`, and `wait_for_mpcc_disconnect_sequence`; this may be intentional for DCN42 but is a point to verify when enabling sequence execution on this generation. Optional hooks and `NULL` entries still require guarded callers.

## Test/Build Signals
Compilation validates symbol availability and callback type compatibility. Runtime validation includes DCN42 hardware init, boot power-down, stream enable, plane updates, DCN42 bandwidth prepare/optimize with PG, RMCM LUT programming, CM histogram updates, DMUB lock behavior, and inherited DCN401 front-end behavior through the composed table.
