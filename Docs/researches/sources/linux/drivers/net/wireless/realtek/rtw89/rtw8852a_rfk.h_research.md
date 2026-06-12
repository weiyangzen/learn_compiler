# Research: sources/linux/drivers/net/wireless/realtek/rtw89/rtw8852a_rfk.h

## Purpose

`rtw8852a_rfk.h` declares the public RTL8852A RF calibration entry points. It separates chip initialization/channel code from the large RFK implementation in `rtw8852a_rfk.c`.

The exported operations cover RC calibration, DAC calibration, IQ calibration, RX DC calibration, digital predistortion calibration and tracking, TSSI setup/tracking, scan-time TSSI adjustment, and scan notifications.

## Important APIs and Data Structures

The header declares these calibration APIs:

- `rtw8852a_rck()` for RF RC calibration.
- `rtw8852a_dack()` for DAC/ADC DC calibration.
- `rtw8852a_iqk()` for IQ calibration.
- `rtw8852a_rx_dck()` for RX DC calibration, with an `is_afe` selector.
- `rtw8852a_dpk()` for digital predistortion calibration.
- `rtw8852a_dpk_track()` for DPK thermal/power tracking.
- `rtw8852a_tssi()` for TSSI initialization on a channel context.
- `rtw8852a_tssi_scan()` for band/channel-change TSSI refresh.
- `rtw8852a_tssi_track()` for periodic TSSI tracking.
- `rtw8852a_wifi_scan_notify()` for scan start/end adjustments.

All functions take `struct rtw89_dev *`. Most channel-sensitive operations also take `enum rtw89_phy_idx` and/or `enum rtw89_chanctx_idx`, reflecting RTL8852A's dual-path and channel-context-aware calibration.

## Control Flow

There is no implementation in the header. The intended flow is callback-driven: `rtw8852a.c` wires these functions into its `struct rtw89_chip_ops` RFK hooks. Common core/channel code calls the chip ops, and those calls enter the implementations declared here.

Initialization typically calls RCK, DACK, and RX DCK. Channel calibration calls RX DCK, IQK, TSSI, and DPK. Periodic tracking calls DPK and TSSI tracking. Scan start/end calls the scan notification function to temporarily adjust TSSI averaging and TXAGC behavior.

## Dependencies

The header includes `core.h` for `struct rtw89_dev`, `struct rtw89_chan`, PHY index enums, and channel-context enums.

The implementation behind these prototypes depends on RF/BB register definitions, RFK table parsers, Bluetooth coexistence notifications, and chip-specific BB helpers, but those are intentionally not exposed by this header.

## Integration Points

`rtw8852a.c` is the direct consumer: it includes this header and assigns the functions to `.rfk_init`, `.rfk_channel`, `.rfk_band_changed`, `.rfk_scan`, and `.rfk_track` flows.

`rtw8852a_rfk.c` is the definition provider. It also uses the prototypes as its external contract to avoid exposing many private helper routines.

The common `rtw89` channel and calibration scheduler integrates through the chip ops table rather than by calling these functions directly in most cases.

## Risks

The prototypes encode required context. Dropping `chanctx_idx` from calibration paths would lose channel-context awareness needed by coexistence notifications and channel lookups.

The scan notification API is stateful: start and end calls must be balanced by the caller or TSSI defaults/averaging can remain in a scan-specific state.

Most functions have no return value, so failures in polling or calibration internals are reported through debug/warn logs and state flags rather than direct error propagation.

## Test/Build Signals

Build signals include no prototype mismatches between `rtw8852a.c`, `rtw8852a_rfk.c`, and this header.

Runtime signals include successful RFK initialization, channel-change calibration, scan start/end transitions, periodic TSSI/DPK tracking, and Bluetooth coexistence notifications around RFK windows. Debug categories `RTW89_DBG_RFK`, `RTW89_DBG_RFK_TRACK`, and `RTW89_DBG_TSSI` are important observability channels.
