# Research: sources/linux/drivers/net/wireless/realtek/rtw89/rtw8851b_rfk.h

## Purpose

`rtw8851b_rfk.h` declares the RTL8851B RF calibration and RF channel-control functions implemented by `rtw8851b_rfk.c`. It is the interface between the main RTL8851B chip file and the calibration implementation for AACK, LCK, RCK, DACK, IQK, RX DCK, DPK, TSSI, scan notifications, and RF channel programming.

## Important APIs and Data Structures

- `rtw8851b_aack(struct rtw89_dev *rtwdev)` performs analog auto calibration used with LCK flows.
- `rtw8851b_lck_init()`, `rtw8851b_lck_track()` initialize and track LO/synthesizer calibration against thermal drift.
- `rtw8851b_rck()` and `rtw8851b_dack()` expose resistor calibration and DAC calibration.
- `rtw8851b_iqk()`, `rtw8851b_rx_dck()`, and `rtw8851b_dpk()` run channel-dependent IQ, RX DC, and digital pre-distortion calibration for a PHY/channel context.
- `rtw8851b_dpk_init()` and `rtw8851b_dpk_track()` initialize and periodically maintain DPK state.
- `rtw8851b_tssi()` and `rtw8851b_tssi_scan()` program TSSI calibration for connected and scan/band-change contexts.
- `rtw8851b_wifi_scan_notify()` handles scan-start/scan-end RFK side effects.
- `rtw8851b_set_channel_rf()` programs RF channel and bandwidth from `struct rtw89_chan`.

The header declares no custom data structures. It uses rtw89 core types: `struct rtw89_dev`, `struct rtw89_chan`, `enum rtw89_phy_idx`, and `enum rtw89_chanctx_idx`.

## Control Flow

This header has no executable control flow. The intended call flow is from `rtw8851b.c` chip operations into these functions. Initialization calls LCK init, DPK init, AACK, RCK, DACK, and RX DCK. Channel RFK calls RX DCK, IQK, TSSI, and DPK for the active `rtw89_vif_link` channel context. Scan and band-change hooks call the TSSI scan/notification functions. Channel programming calls `rtw8851b_set_channel_rf()` after MAC and BB channel configuration.

## Dependencies

The header includes `core.h` for `struct rtw89_dev`, `struct rtw89_chan`, and the PHY/channel-context enums. Its implementation dependencies live in `rtw8851b_rfk.c`, which includes RF, PHY, MAC, coexistence, debug, register, and RFK table headers.

Any source including this header must already be part of the rtw89 build environment where the common core types and enum definitions are available.

## Integration Points

- `rtw8851b.c` includes this header and wires these functions into `rtw8851b_chip_ops` helper flows.
- `rtw8851b_set_channel()` calls `rtw8851b_set_channel_rf()` as the RF layer of MAC/BB/RF channel setup.
- RFK lifecycle hooks in the chip file use these prototypes for init, channel calibration, scan handling, band-change handling, and periodic tracking.
- Coexistence and scheduler side effects are encapsulated in the implementation, so callers can use these APIs without open-coding BT notifications or TX stop/resume.

## Risks

- Prototype drift between this header and `rtw8851b_rfk.c` breaks the chip build or, worse, hides wrong call signatures if declarations are duplicated elsewhere.
- The APIs assume valid `rtwdev`, PHY index, and channel-context index inputs. Callers must ensure the referenced channel context exists before invoking channel-dependent RFK functions.
- These functions are hardware-stateful. Calling them out of the intended power/channel lifecycle can disrupt RF state, scheduler state, or coexistence timing.
- `rtw8851b_tssi_scan()` accepts a direct `struct rtw89_chan *`, while most other channel-dependent calls accept `chanctx_idx`; callers must pass the correct channel source for scan versus connected operation.

## Test and Build Signals

- A normal rtw89 RTL8851B build should catch declaration/definition mismatches for every function in this header.
- Chip initialization tests should confirm callers can link to all RFK entry points from `rtw8851b.c`.
- Runtime RFK logs should show the declared functions being reached during init, channel changes, scans, and tracking.
- Static analysis should flag no unused or missing prototypes when `rtw8851b_rfk.c` and `rtw8851b.c` are built together.
