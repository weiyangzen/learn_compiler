# Research: sources/linux/drivers/gpu/drm/amd/display/dc/hwss/dcn32/dcn32_hwseq.h

## Purpose

This header declares the DCN32 hardware sequencer entry points implemented by `dcn32_hwseq.c`. It is the public intra-driver contract used by DCN32 init code and later DCN generations that reuse DCN32 sequencing helpers.

## Important APIs and Data Structures

- Power and clock-domain declarations: `dcn32_dsc_pg_control()`, `dcn32_enable_power_gating_plane()`, `dcn32_hubp_pg_control()`, `dcn32_dsc_pg_status()`, and `dcn32_update_dsc_pg()`.
- Initialization and boot declarations: `dcn32_init_hw()` and `dcn32_init_blank()`.
- MALL/SubVP declarations: `dcn32_apply_idle_power_optimizations()`, `dcn32_commit_subvp_config()`, `dcn32_program_mall_pipe_config()`, `dcn32_update_mall_sel()`, `dcn32_update_force_pstate()`, phantom stream helpers, and SubVP lock helpers.
- Color and transfer-function declarations: `dcn32_set_mcm_luts()`, `dcn32_set_input_transfer_func()`, `dcn32_set_mpc_shaper_3dlut()`, and `dcn32_set_output_transfer_func()`.
- Stream and timing declarations: `dcn32_update_odm()`, `dcn32_update_dsc_on_stream()`, `dcn32_calculate_dccg_k1_k2_values()`, `dcn32_calculate_pix_rate_divider()`, `dcn32_resync_fifo_dccg_dio()`, `dcn32_unblank_stream()`, and `dcn32_disable_link_output()`.
- It includes `hw_sequencer_private.h`, which supplies the sequencer-private structures, pipe context types, and block-sequence parameter declarations used in prototypes.

## Control Flow

The header itself has no executable control flow. Its declarations shape control flow by allowing `dcn32_init.c` to populate public `hw_sequencer_funcs` and private `hwseq_private_funcs` tables. Other DCN versions can include this header to reuse selected DCN32 helpers while overriding only version-specific behavior.

## Dependencies

The file forward-declares `struct dc` but relies on included private hardware sequencer definitions for `struct dce_hwseq`, `struct dc_state`, `struct pipe_ctx`, `struct dc_plane_state`, `struct dc_stream_state`, `struct timing_generator`, `struct dc_link_settings`, `struct dc_link`, `struct link_resource`, `enum signal_type`, and `union block_sequence_params`.

## Integration Points

- `dcn32_init.c` uses these prototypes to install callbacks.
- `dcn35_init.c` and `dcn351_init.c` reuse several DCN32 declarations for transfer functions, unblanking, pixel-rate divider calculation, DSC PG status, MALL/LUT handling, and link handling.
- The header forms a stable callback boundary between resource/version construction code and the implementation file.

## Risks

- Function signatures must match the callback table fields exactly; mismatches can break builds or cause incorrect callback dispatch.
- The declaration `dcn32_cab_for_ss_control()` is present although this subset does not show a matching implementation in `dcn32_hwseq.c`; consumers should verify whether it is implemented elsewhere or stale.
- Since later generations include this header, changing a prototype can break multiple DCN version init files.

## Test and Build Signals

- Compile checks are the primary signal for this header: unresolved symbols, duplicate prototypes, and callback assignment mismatches should surface at build time.
- Runtime coverage is indirect through DCN32/DCN35/DCN351 callback tables that call the declared functions.
