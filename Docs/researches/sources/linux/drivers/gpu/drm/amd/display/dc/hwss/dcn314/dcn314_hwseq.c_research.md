# Research: sources/linux/drivers/gpu/drm/amd/display/dc/hwss/dcn314/dcn314_hwseq.c

## Purpose
This file implements DCN 3.1.4-specific HWSS behavior for ODM/DSC programming, DSC and plane power gating, DCCG pixel-rate divider calculation, DIO FIFO resync, DPP root-clock and power-gating control, and link-output disable workarounds.

## Important APIs/Data Structures
Key exports are `dcn314_update_odm`, `dcn314_dsc_pg_control`, `dcn314_enable_power_gating_plane`, `dcn314_calculate_dccg_k1_k2_values`, `dcn314_calculate_pix_rate_divider`, `dcn314_resync_fifo_dccg_dio`, `dcn314_dpp_root_clock_control`, `dcn314_disable_link_output`, and `dcn314_dpp_pg_control`. Internal helpers include `update_dsc_on_stream`, `get_odm_config`, `dcn314_is_pipe_dig_fifo_on`, and `apply_symclk_on_tx_off_wa`. Important structures include `dc`, `dce_hwseq`, `pipe_ctx`, `display_stream_compressor`, `dc_stream_state`, `mpc`, `dccg`, `dc_link`, and `link_resource`.

## Control Flow
ODM update computes OPP instances and slice widths, programs ODM combine or bypass, clears rate control, enables secondary OPP clocks, and updates/disconnects DSC as needed. DSC programming configures per-ODM-slice DSC blocks and OPTC DSC mode. Pixel-rate divider calculation chooses K1/K2 divisors based on 128b/132b DP, HDMI/DVI, YCbCr420, two-pixels-per-container, and ODM factor. FIFO resync temporarily disables eligible inactive/virtual OTGs, triggers DCCG DIO FIFO resync, and restores ODM/CRTC state. Link disable blanks eDP when needed, optionally locks DMCU PHY, calls link HWSS disable, traces the sequence, and applies a SYMCLK-on-TX-off workaround.

## Dependencies
The file depends on DCE HWSEQ, DCN10 helpers, DCN20 OPTC, DCN30 color common, DCCG, clock manager, hubp/hubbub, timing generator, OPP, MPC, MCIF writeback, DMUB, link HWSS/service, DPCD definitions, link encoder config, VPG, I2C, and DSC interfaces. Register helpers program power-gating and IP-request registers.

## Integration Points
`dcn314_init.c` installs these functions into the public/private DCN314 HWSS tables. The code also calls generic resource helpers and link HWSS interfaces to coordinate ODM, DSC, DIO, and PHY state with the broader display pipeline.

## Risks
ODM and DSC programming must keep slice counts, OPP instances, and DSC block ownership synchronized. FIFO resync mixes new context and current state around `current_pipe_idx`, so wrong context selection can disturb active streams. Link disable changes PHY/SYMCLK state and relies on workaround refcounts. Power-gating register instance coverage differs from DCN31 and must match DCN314 hardware.

## Test/Build Signals
Build should catch missing helper declarations and function pointer mismatches. Runtime signals include ODM combine/bypass, DSC enable/disable across ODM pipes, DP 128b/132b pixel-rate divider behavior, FIFO resync after pipe updates, TMDS/SYMCLK link disable, DPP/DSC power gating, and cursor disable behavior when DPP power gating is disabled.
