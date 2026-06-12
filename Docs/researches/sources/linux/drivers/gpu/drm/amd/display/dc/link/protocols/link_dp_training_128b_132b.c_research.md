# Research: sources/linux/drivers/gpu/drm/amd/display/dc/link/protocols/link_dp_training_128b_132b.c

## Purpose
`link_dp_training_128b_132b.c` implements DP 2.x 128b/132b link-training policy and sequence. It performs channel EQ and CDS done polling, manages TX FFE preset updates, decides default 128b/132b training settings, and selects LTTPR mode for this encoding.

## Important APIs/Data Structures
Public APIs are `dp_perform_128b_132b_link_training`, `decide_128b_132b_training_settings`, and `dp_decide_128b_132b_lttpr_mode`. Private helpers include `dpcd_128b_132b_set_lane_settings`, `dpcd_128b_132b_get_aux_rd_interval`, `dp_perform_128b_132b_channel_eq_done_sequence`, and `dp_perform_128b_132b_cds_done_sequence`. Important fields in `struct link_training_settings` include `pattern_for_cr`, `pattern_for_eq`, `pattern_for_cds`, EQ/CDS timing limits, loop count limit, lane settings, and LTTPR mode.

## Control Flow
`dp_perform_128b_132b_link_training` writes link settings, optionally falls back to legacy 8b/10b debug behavior, runs the channel-EQ done sequence, and then runs the CDS done sequence. The channel-EQ sequence sends TPS1, writes the training pattern, reads AUX interval and lane adjustment, switches to TPS2, writes pattern plus FFE lane settings, polls channel EQ completion with loop and LT_FAILED limits, then polls EQ interlane alignment with a wait-time limit. The CDS sequence writes TPS2_CDS and polls for symbol lock plus CDS interlane alignment. Settings decision initializes defaults such as 2500 us pattern times, 400 ms EQ wait, 20 EQ loops, and per-hop CDS wait based on LTTPR count.

## Dependencies
The file includes `link_dp_training_128b_132b.h`, `link_dp_training_8b_10b.h`, `link_dpcd.h`, `link_dp_phy.h`, and `link_dp_capability.h`. It uses common training helpers for DPCD writes, lane status reads, lane-setting decisions, wait intervals, and hardware pattern/lane programming.

## Integration Points
Generic `dp_perform_link_training` dispatches here when `link_dp_get_encoding_format` reports `DP_128b_132b_ENCODING`. Capability code influences it through reported UHBR rates and LTTPR capabilities. PHY code applies FFE lane settings through the common lane-setting interface.

## Risks
Loop and timeout limits determine whether training fails as max-loop, channel-EQ timeout, CDS timeout, or LT_FAILED. AUX interval reads can change dynamically and are re-read during channel-EQ polling. The debug `legacy_dp2_lt` path uses 8b/10b training settings even for a 128b/132b link setting, so it should remain a diagnostic path. Default settings assume disallowed per-lane settings and non-transparent LTTPR when LTTPR is present.

## Test/Build Signals
Build signals include access to 128b/132b DPCD unions and common training helpers. Runtime signals include successful UHBR link training, logs for channel EQ and CDS completion, correct handling of LT_FAILED, max loop, and timeout failures, and correct FFE preset DPCD writes.
