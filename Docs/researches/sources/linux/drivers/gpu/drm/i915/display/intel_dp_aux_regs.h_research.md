# Research: sources/linux/drivers/gpu/drm/i915/display/intel_dp_aux_regs.h

## Purpose
This header defines MMIO register addresses and bit fields for Intel DisplayPort AUX channel control and data registers across platform generations, including PCH, VLV, XeLPDP, and Xe2LPD/PICA cases.

## Important APIs and Data Structures
The core register macros are `DP_AUX_CH_CTL(aux_ch)`, `VLV_DP_AUX_CH_CTL(aux_ch)`, `PCH_DP_AUX_CH_CTL(aux_ch)`, `XELPDP_DP_AUX_CH_CTL(i915__, aux_ch)`, and matching `*_DATA(aux_ch, i)` macros for the five 32-bit data registers. Control bits include `DP_AUX_CH_CTL_SEND_BUSY`, `DONE`, `INTERRUPT`, timeout and receive-error bits, message size fields, precharge/sync pulse fields, AKSV select, test-mode bits, TBT IO, and XeLPDP power request/status bits.

The helper macro `__xe2lpd_aux_ch_idx()` remaps AUX channel numbering for display version 20+ where USBC AUX channels occupy a different register range. `XE2LPD_PICA_PW_CTL` and its request/status bits expose PICA power-well control.

## Control Flow
This file contains no executable control flow. Callers choose a register macro based on platform and AUX channel, program the control register with message size/timing/options, and read or write up to five data registers for the AUX packet payload.

## Dependencies
The header depends on `intel_display_reg_defs.h` for `_MMIO`, `_MMIO_PORT`, `_PORT`, `_PICK_EVEN_2RANGES`, `REG_BIT`, `REG_GENMASK`, and `REG_FIELD_PREP`. It also assumes AUX channel enum values such as `AUX_CH_A` and `AUX_CH_USBC1` are available to includers.

## Integration Points
These definitions are consumed by the low-level i915 AUX transaction implementation, HDCP AKSV handling, DP DDC/DPCD access, PSR/GTC/FS AUX payload paths, and platform power-management code. The data register layout encodes the DP AUX hardware limit of 20 bytes each direction.

## Risks
Register address selection is platform-sensitive. Incorrect AUX channel remapping on Xe2LPD or wrong PCH/VLV address selection can direct transactions to the wrong hardware block. Timing field misuse can cause AUX timeouts, and message-size mistakes can corrupt DPCD/DDC transfers. Bit aliases differ by generation, so callers must only use fields valid for their platform.

## Test and Build Signals
Build signals are mostly macro and enum availability. Runtime validation comes from successful DP AUX transactions: EDID reads, DPCD probing, HDCP register access, eDP panel control, and lack of AUX timeout/receive-error logging on each supported platform family.
