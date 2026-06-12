# Research: sources/linux/drivers/net/wireless/realtek/rtw89/rtw8852c_rfk.h

## Purpose

This header declares the RTL8852C RF calibration and RF channel-control entry points used by the main 8852C chip implementation. It is the narrow public interface between `rtw8852c.c` chip ops and the detailed RFK implementation in `rtw8852c_rfk.c`.

## Important APIs/Data Structures

- `rtw8852c_mcc_get_ch_info()` updates RFK multi-channel context bookkeeping for the selected PHY.
- `rtw8852c_rck()`, `rtw8852c_dack()`, `rtw8852c_iqk()`, `rtw8852c_rx_dck()`, and `rtw8852c_dpk()` expose one-shot RF calibration operations.
- `rtw8852c_rx_dck_track()`, `rtw8852c_dpk_track()`, and `rtw8852c_lck_track()` expose periodic thermal/tracking calibration operations.
- `rtw8852c_dpk_init()` and `rtw8852c_lck_init()` initialize calibration state before tracking or per-channel RFK uses it.
- `rtw8852c_tssi()`, `rtw8852c_tssi_scan()`, and `rtw8852c_tssi_cont_en_phyidx()` configure or gate TSSI power tracking for a PHY/channel.
- `rtw8852c_wifi_scan_notify()` lets scan start/end preserve or restore scan-sensitive TSSI TXAGC state.
- `rtw8852c_set_channel_rf()` programs RF-side channel and bandwidth state from `struct rtw89_chan`.
- `rtw8852c_rfk_chanctx_cb()` receives channel-context lifecycle events, mainly to disable or restore DPK around MCC operation.

## Control Flow

- The header itself has no runtime control flow. Its declarations define the sequence that `rtw8852c.c` uses in chip callbacks: initialize RFK, program RF channel, run per-channel RFK, handle scan/band-change notifications, and periodically track thermal-sensitive calibrations.
- Most routines accept `struct rtw89_dev *` plus `enum rtw89_phy_idx` or `enum rtw89_chanctx_idx`, allowing the implementation to select path A, path B, or both depending on DBCC and channel context state.
- Functions receiving `const struct rtw89_chan *` are read-only consumers of resolved channel state and should not mutate channel ownership.

## Dependencies

- Includes `core.h` for `struct rtw89_dev`, `struct rtw89_chan`, `enum rtw89_phy_idx`, `enum rtw89_chanctx_idx`, and `enum rtw89_chanctx_state`.
- Implemented by `rtw8852c_rfk.c` and consumed by `rtw8852c.c`.
- Depends on the main 8852C header and table files indirectly through the implementation, but this interface intentionally keeps only core RTW89 types in its signature set.

## Integration Points

- Main chip ops call `rtw8852c_lck_init()`, `rtw8852c_dpk_init()`, `rtw8852c_rck()`, `rtw8852c_dack()`, and `rtw8852c_rx_dck()` during RFK init.
- Per-channel RFK in `rtw8852c.c` calls `rtw8852c_mcc_get_ch_info()`, `rtw8852c_rx_dck()`, `rtw8852c_iqk()`, `rtw8852c_tssi()`, and `rtw8852c_dpk()`.
- Channel switching calls `rtw8852c_set_channel_rf()` after MAC and BB channel programming.
- Band-change and scan hooks call `rtw8852c_tssi_scan()` and `rtw8852c_wifi_scan_notify()` to keep TSSI state coherent.
- RFK tracking calls `rtw8852c_dpk_track()`, `rtw8852c_lck_track()`, and `rtw8852c_rx_dck_track()`.
- Channel context notifications call `rtw8852c_rfk_chanctx_cb()` to adjust DPK behavior around MCC start/stop.

## Risks

- The interface exposes operations that must be called in a hardware-safe order. Running IQK, DPK, TSSI, or RX DCK without the surrounding scheduler/BTC/channel sequencing from `rtw8852c.c` can disrupt traffic.
- The PHY and channel-context parameters must match. Passing the wrong `phy_idx` or `chanctx_idx` under DBCC/MCC can calibrate the wrong RF path or apply coefficients for the wrong channel.
- `rtw8852c_tssi_cont_en_phyidx()` and scan notification calls affect transmit-power tracking state; incorrect pairing around channel changes or scans can leave stale TXAGC offsets active.
- Because the header does not encode locking or scheduler requirements, callers must preserve the sequencing contract documented by the implementation.

## Test/Build Signals

- Build signal: all prototypes should match the definitions in `rtw8852c_rfk.c` and calls from `rtw8852c.c` without implicit declaration or type mismatch warnings.
- Link signal: enabling RTL8852C support should resolve all RFK symbols referenced by `rtw8852c.c`.
- Runtime signal: chip RFK init, channel RFK, scan notification, tracking, and MCC callbacks should all reach these entry points and produce expected RFK/TSSI debug traces.
- Regression signal: any signature change must be reflected in the chip ops caller and should be tested on normal single-channel, DBCC, scan, and MCC flows.
