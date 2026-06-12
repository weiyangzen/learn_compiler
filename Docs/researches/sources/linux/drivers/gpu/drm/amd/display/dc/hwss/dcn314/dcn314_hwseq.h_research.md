# Research: sources/linux/drivers/gpu/drm/amd/display/dc/hwss/dcn314/dcn314_hwseq.h

## Purpose
This header declares DCN 3.1.4-specific HWSS hooks for ODM, DSC, power gating, clock divider calculation, FIFO resync, DPP root clock control, and link output disable.

## Important APIs/Data Structures
It declares `dcn314_update_odm`, `dcn314_dsc_pg_control`, `dcn314_enable_power_gating_plane`, `dcn314_calculate_dccg_k1_k2_values`, `dcn314_calculate_pix_rate_divider`, `dcn314_resync_fifo_dccg_dio`, `dcn314_dpp_root_clock_control`, `dcn314_disable_link_output`, and `dcn314_dpp_pg_control`. It includes `hw_sequencer_private.h` and forward declares `struct dc`.

## Control Flow
No executable flow is present. `dcn314_init.c` consumes these declarations to build DCN314 function tables.

## Dependencies
The declarations rely on shared types including `dc`, `dc_state`, `pipe_ctx`, `dce_hwseq`, `dc_stream_state`, `dc_link`, `link_resource`, and `signal_type`.

## Integration Points
This header is the public contract between `dcn314_hwseq.c` and DCN314 init/link/pipe sequencing code.

## Risks
Because these functions are table hooks and link hooks, signature drift can break both HWSS construction and link-control paths. The API surface is hardware-specific and should not be assumed valid for other generations.

## Test/Build Signals
Compilation verifies declaration/definition agreement. Runtime validation occurs through DCN314 ODM/DSC, DCCG, power-gating, and link-output operations.
