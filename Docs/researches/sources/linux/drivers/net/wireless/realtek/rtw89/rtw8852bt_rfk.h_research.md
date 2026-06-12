# Research: sources/linux/drivers/net/wireless/realtek/rtw89/rtw8852bt_rfk.h

## Purpose

`rtw8852bt_rfk.h` declares the RTL8852BT RF calibration and RF channel-control entry points implemented in `rtw8852bt_rfk.c`. It is the public contract used by the chip descriptor implementation in `rtw8852bt.c`.

## Important APIs and Data Structures

- Calibration entry points: `rtw8852bt_rck`, `rtw8852bt_dack`, `rtw8852bt_iqk`, `rtw8852bt_rx_dck`, `rtw8852bt_dpk_init`, `rtw8852bt_dpk`, and `rtw8852bt_dpk_track`.
- TSSI entry points: `rtw8852bt_tssi`, `rtw8852bt_tssi_scan`, and `rtw8852bt_wifi_scan_notify`.
- RF channel and MCC entry points: `rtw8852bt_set_channel_rf`, `rtw8852bt_mcc_get_ch_info`, and `rtw8852bt_rfk_chanctx_cb`.
- Shared argument types: `struct rtw89_dev`, `struct rtw89_chan`, `enum rtw89_phy_idx`, and `enum rtw89_chanctx_idx`.

## Control Flow

This header does not execute logic. It establishes call boundaries: `rtw8852bt.c` invokes these routines during chip initialization, channel changes, scans, RFK tracking, and channel-context transitions; `rtw8852bt_rfk.c` provides the implementation.

## Dependencies

The direct dependency is `core.h`, which provides the common rtw89 device, channel, PHY, and channel-context types used in the prototypes.

## Integration Points

- Chip operation callbacks in `rtw8852bt.c` depend on these prototypes for RFK orchestration.
- RF channel setup is split: `rtw8852bt.c` handles MAC/BB channel setup, while `rtw8852bt_set_channel_rf()` handles RF registers.
- Scan and band-change callbacks flow into TSSI-specific functions declared here.
- MCC/channel-context callback wiring uses `rtw8852bt_rfk_chanctx_cb`.

## Risks

- Prototype drift between this header and `rtw8852bt_rfk.c` would break the build or silently alter callback semantics if callers are updated inconsistently.
- Several functions take both PHY index and channel-context index. Swapping or defaulting these incorrectly at call sites can calibrate the wrong channel or path.
- The header gives no locking or power-state requirements; callers must follow the sequencing visible in `rtw8852bt.c`.

## Test and Build Signals

- A module build validates signature agreement for all RFK entry points.
- Runtime RFK init/channel/scan flows validate that the declared functions are linked and reachable from chip ops.
- Warnings around RFK start/stop, TX scheduler pause/resume, or MCC transitions would point to misuse of the declared entry points.
