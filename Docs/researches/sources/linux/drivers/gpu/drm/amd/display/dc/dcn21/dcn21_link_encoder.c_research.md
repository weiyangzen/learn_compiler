# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dcn21/dcn21_link_encoder.c

## Purpose
This file implements DCN2.1 link encoder construction and DP PHY acquisition/release behavior, including a software PHY sequence configuration path used when VBIOS execution tables are avoided.

## Important APIs/Data Structures
Important functions are `dcn21_link_encoder_enable_dp_output()` and `dcn21_link_encoder_construct()`. Internal helpers include `update_cfg_data()`, `dcn21_link_encoder_acquire_phy()`, `dcn21_link_encoder_release_phy()`, MST enable, and disable output. `dcn21_mpll_cfg_ref[]` contains MPLL configurations for RBR, HBR, HBR2, and HBR3. `struct dcn21_link_encoder` adds `phy_seq_cfg` to the DCN10 encoder base.

## Control Flow
DP enable first acquires the PHY. USB-C links verify that DP alt disable is not asserted, clear the ACK, delay, and recheck before enabling the DP reference clock. If VBIOS tables are allowed, the path delegates to the DCN10 DP enable. If avoided, it fills PHY sequence config by link rate, configures the encoder, and runs setup. MST enable also acquires the PHY then delegates. Disable delegates to DCN10 and releases the PHY for DP signals. Construction initializes base identity, registers, preferred DIG engine for UNIPHY A-G, output signal mask, VBIOS capability overrides, and HDMI disable debug behavior.

## Dependencies
The file depends on `reg_helper`, Linux delay APIs, core link encoder types, DCN20/DCN10 inherited encoder helpers, BIOS capability callbacks, and HPD/GPIO structures.

## Integration Points
Resource construction instantiates DCN21 link encoders. Link training and stream enable code call the generic link encoder vtable and receive DCN21-specific DP PHY handling while most operations remain inherited.

## Risks
Lane mapping is marked TODO and currently enables all four lanes. PHY acquisition asserts if USB-C alt disable is set. `dcn21_link_encoder_enable_dp_output()` can return after acquiring the PHY if `update_cfg_data()` fails without explicitly releasing it. Correct MPLL config depends on link-rate coverage.

## Test/Build Signals
Build needs all inherited link encoder symbols and DCN21 register fields. Runtime validation should cover RBR/HBR/HBR2/HBR3 DP, MST, USB-C alt-mode acquire/release, debug `avoid_vbios_exec_table`, HDMI 2.0 disable, HPD, and FEC state.
