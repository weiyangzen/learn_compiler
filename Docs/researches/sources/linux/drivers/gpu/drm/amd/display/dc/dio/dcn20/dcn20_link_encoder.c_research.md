# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dio/dcn20/dcn20_link_encoder.c

## Purpose
This file implements the DCN20 link encoder as an extension of DCN10, adding FEC control, DCN20 AUX initialization, USB-C alt-mode capability adjustment, and an alternate DP enable path for avoiding VBIOS execution.

## Important APIs/Data Structures
`dcn20_link_encoder_construct` installs `dcn20_link_enc_funcs` on the embedded DCN10 base. New operations include `enc2_fec_set_enable`, `enc2_fec_set_ready`, `enc2_fec_is_active`, `link_enc2_read_state`, `dcn20_link_encoder_enable_dp_output`, `dcn20_link_encoder_is_in_alt_mode`, and `dcn20_link_encoder_get_max_link_cap`. It uses `struct dcn20_link_encoder`, `struct dpcssys_phy_seq_cfg`, and `struct mpll_cfg`.

## Control Flow
FEC helpers directly set/read `DP_DPHY_CNTL` fields. `update_cfg_data` maps link rate to an MPLL configuration table and marks enabled lanes. DP output enable delegates to DCN10 unless `debug.avoid_vbios_exec_table` is set; in that case it prepares local PHY sequence config, configures lanes, and sets DIG to DP mode. Max capability starts with DCN10 capability reporting and clamps lane count to two if USB-C alt mode is active but not DP4. AUX hardware init writes golden-table values when present, otherwise default DPHY values, then initializes AUX and TMDS legacy control.

## Dependencies
It includes DCN20 and DCN10 link encoder headers, register helpers, BIOS/core types, stream encoder headers, and GPIO service support. It reuses many DCN10 functions.

## Integration Points
DCN20 resource construction exposes a generic `link_encoder` that mostly behaves like DCN10 with added FEC and USB-C awareness. Link training, DSC/FEC flows, and alt-mode handling use these callbacks.

## Risks
The avoid-VBIOS path only prepares part of the sequence in this file, so correctness depends on other PHY programming not shown here. Alt-mode lane limiting depends on `DP_IS_USB_C` and `RDPCS_PHY_DPALT_*` fields. Static MPLL tables must match supported link rates.

## Test/Build Signals
Build requires DCN20 field additions from the header and DCN10 helper symbols. Runtime signals include FEC active reporting, AUX reliability, proper lane-count clamping in USB-C DP2 mode, and DP enable success both with and without VBIOS execution.
