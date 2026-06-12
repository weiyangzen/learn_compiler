# Research: sources/linux/drivers/gpu/drm/amd/display/dc/hpo/dcn31/dcn31_hpo_dp_link_encoder.c

## Purpose
Implements the DCN3.1 HPO DisplayPort 2.x link encoder. It controls link PHY enable/disable, DP 128b/132b test patterns, MST stream allocation tables, throttled VCP rate programming, alt-mode detection, VBIOS transmitter control, FFE presets, and state readback.

## Important APIs and Data Structures
- `dcn31_hpo_dp_link_enc_enable()` and `dcn31_hpo_dp_link_enc_disable()` control DPHY and link encoder clocks.
- `dcn31_hpo_dp_link_enc_set_link_test_pattern()` programs video, training, PRBS, custom, and square patterns.
- `dcn31_hpo_dp_link_enc_update_stream_allocation_table()` writes up to four VC allocation rows and triggers SAT update.
- `dcn31_hpo_dp_link_enc_set_throttled_vcp_size()` converts fixed-point slots per MTP into X/Y register fields.
- `dcn31_hpo_dp_link_enc_enable_dp_output()` and `dcn31_hpo_dp_link_enc_disable_output()` wrap BIOS transmitter control.
- `dcn31_hpo_dp_link_encoder_funcs` publishes the implementation through `struct hpo_dp_link_encoder_funcs`.

## Control Flow
Link enable checks current status, enables clocks, conditionally resets DPHY, then programs enable, precoder, and lane count. Test-pattern setup switches on `dp_phy_pattern` and writes mode/select/custom registers. MST allocation writes VC0-VC3 rows, triggers SAT update, and waits for pending to clear. PHY output enable records transmitter/HPD state and calls VBIOS; disable reverses transmitter then disables the encoder.

## Dependencies
The file depends on DC BIOS types, its header, `reg_helper.h`, and `stream_encoder.h`. It uses Display Core fixed-point helpers, link settings, MST allocation structures, VBIOS `transmitter_control`, and logger/debug macros.

## Integration Points
Resource construction calls `hpo_dp_link_encoder31_construct()` to install the function table and register metadata. Link training and DP MST payload code call the function table. VBIOS integration handles physical transmitter power/control while this file programs HPO link encoder registers.

## Risks
Custom pattern handling assumes `custom_pattern` contains at least 33 bytes. Lane count encoding only distinguishes 1, 2, and otherwise 4 lanes. SAT update waits have fixed retry limits. BIOS command failures break to debugger after logging. Alt-mode detection asserts transmitter range A through E.

## Test and Build Signals
Build must resolve HPO DP enums, BIOS transmitter structures, and register fields. Runtime signals include successful DP2 link bring-up, link training pattern changes, MST payload allocation updates, FFE preset programming, and accurate debug state readback.
