# Research: sources/linux/drivers/net/wireless/realtek/rtw89/rtw8922d_rfk.h

## Purpose
This header declares the RTL8922D RF calibration interface used by the main chip implementation. It exposes RF channel programming, TSSI continuous tracking control, RFK hardware and MLO hooks, channel-switch pre/post hooks, LCK tracking, and the post-NCTL RFK table.

## Important APIs/Data Structures
- `rtw8922d_nctl_post_defs_tbl`: RFK table declared by `rtw8922d_rfk.c` and referenced by `rtw8922d_chip_info` as `nctl_post_table`.
- `rtw8922d_tssi_cont_en_phyidx()`: public TSSI tracking gate.
- `rtw8922d_set_channel_rf()`: RF register channel/bandwidth programming entry.
- `rtw8922d_rfk_hw_init()` and `rtw8922d_rfk_mlo_ctrl()`: RFK initialization and MLO reload/control hooks.
- `rtw8922d_pre_set_channel_rf()`, `rtw8922d_post_set_channel_rf()`, and `rtw8922d_lck_track()`: channel-switch and tracking callbacks.

## Control Flow
The header itself has no runtime flow. The main chip file calls these functions from chip ops and channel-helper sequencing. The declared NCTL post table is attached to the chip descriptor for parameter loading.

## Dependencies
The header includes `core.h` for `struct rtw89_dev`, `struct rtw89_chan`, `enum rtw89_phy_idx`, and `struct rtw89_rfk_tbl`. It depends on exact definitions in `rtw8922d_rfk.c`.

## Integration Points
This is the boundary between `rtw8922d.c` and RF-specific control in `rtw8922d_rfk.c`. It coordinates RFK table reload, DBCC/MLO synthesizer state, TSSI tracking, and local oscillator calibration tracking with the broader chip ops.

## Risks
Semantic changes to these hooks can break channel-switch ordering in `rtw8922d_set_channel_help()`. The exported NCTL post table is part of chip initialization data; if it is not linked or is inconsistent with chip-info expectations, RF parameter loading can be incomplete.

## Test/Build Signals
Build signals include no unresolved references for the declared table or functions. Runtime signals include successful NCTL post table application, no RFK MLO reload warnings, TSSI tracking restored after channel changes, and LCK tracking only triggering on expected thermal deltas.
