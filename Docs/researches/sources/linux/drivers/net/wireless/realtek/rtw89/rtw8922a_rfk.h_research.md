# Research: sources/linux/drivers/net/wireless/realtek/rtw89/rtw8922a_rfk.h

## Purpose
This header declares the RTL8922A RF calibration helper interface used by the main 8922A chip implementation. It exposes channel RF programming, TSSI continuous tracking control, RFK hardware initialization, and pre/post channel-switch hooks.

## Important APIs/Data Structures
- `rtw8922a_tssi_cont_en_phyidx(...)`: enables or disables TSSI continuous tracking for the relevant RF path or paths.
- `rtw8922a_set_channel_rf(...)`: programs RF channel/bandwidth state from `struct rtw89_chan`.
- `rtw8922a_rfk_hw_init(...)`: performs RFK hardware initialization, including DBCC/MLO RFK setup and PLL changes in the implementation.
- `rtw8922a_pre_set_channel_rf(...)` and `rtw8922a_post_set_channel_rf(...)`: bracket RF channel switching.

## Control Flow
The header itself has no runtime flow. In the integrated chip flow, `rtw8922a.c` calls these declarations through chip operations such as channel setup, channel-help reset sequencing, and RFK initialization.

## Dependencies
The header includes `core.h` for `struct rtw89_dev`, `struct rtw89_chan`, and `enum rtw89_phy_idx`. It depends on `rtw8922a_rfk.c` providing matching definitions.

## Integration Points
This is the boundary between generic 8922A PHY/MAC setup in `rtw8922a.c` and RF-specific operations in `rtw8922a_rfk.c`. It is especially important for DBCC/MLO channel switching, where RF synthesizer state must be coordinated with BB/MAC reset sequencing.

## Risks
Prototype drift would be caught at compile time, but semantic drift is riskier: callers assume the pre/post hooks are safe around halted scheduling and BB reset windows. If implementations change side effects, channel changes and RFK reload state can desynchronize.

## Test/Build Signals
Build signals include clean compilation and no missing definitions for all declared functions. Runtime signals include successful channel changes on single-PHY and DBCC/MLO modes, no TSSI tracking stuck disabled after reset, and stable RFK initialization logs.
