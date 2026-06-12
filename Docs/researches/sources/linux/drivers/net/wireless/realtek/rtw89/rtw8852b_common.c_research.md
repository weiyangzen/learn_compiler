# Research: sources/linux/drivers/net/wireless/realtek/rtw89/rtw8852b_common.c

## Purpose

`rtw8852b_common.c` implements shared RTL8852B-family helper routines behind the `rtw8852bx_info` dispatch table. It covers efuse and phycap parsing, power trim, MAC/BB channel programming, gain compensation, TX power programming, PMAC test TX, BB/RF path control, thermal reads, Bluetooth coexistence register control, PPDU/RSSI conversion, and MAC BB/RF enable/disable.

## Important APIs and Data Structures

Static table data includes PMAC HT20 MCS7 register definitions, BTC pre-AGC enable/disable tables, SCO threshold arrays, LNA/TIA gain tables, and TX-shape DFIR parameter arrays.

Efuse/phycap helpers parse `struct rtw8852bx_efuse` into `rtwdev->efuse`, `rtwdev->tssi`, and gain/trim state. Key routines include `rtw8852bx_efuse_parsing_tssi()`, `_decode_efuse_gain()`, `rtw8852bx_efuse_parsing_gain_offset()`, `__rtw8852bx_read_efuse()`, `rtw8852bx_phycap_parsing_*()`, `__rtw8852bx_read_phycap()`, and `__rtw8852bx_power_trim()`.

Channel and BB helpers include `__rtw8852bx_set_channel_mac()`, `rtw8852bx_ctrl_sco_cck()`, `rtw8852bx_sco_mapping()`, gain error/offset helpers, `rtw8852bx_ctrl_ch()`, bandwidth/ADC helpers, CCK enable/masking, BB reset/setup/pop controls, and `__rtw8852bx_set_channel_bb()`.

TX power helpers include `rtw8852bx_bb_cal_txpwr_ref()`, `rtw8852bx_set_txpwr_ref()`, `rtw8852bx_set_tx_shape()`, SAR/antenna-gain difference handling, `__rtw8852bx_set_txpwr()`, `__rtw8852bx_set_txpwr_ctrl()`, UL TB offset setup, and `__rtw8852bx_init_txpwr_unit()`.

PMAC/TSSI/path helpers include PLCP TX table programming, PMAC packet TX start/stop, BB power setting, TX path configuration, TX mode switch, TSSI backup/restore, BTG/NBTG controls, RX path and RF mode path setup, TX/RX path config, and thermal readout.

BTC and RX-report helpers include `__rtw8852bx_btc_init_cfg()`, WL priority control, BT RSSI conversion, BT counter update, S1 standby, WL RX gain control, PPDU frequency filling, `__rtw8852bx_query_ppdu()`, and `__rtw8852bx_convert_rpl_to_rssi()`.

The exported `rtw8852bx_info` table maps public wrappers in `rtw8852b_common.h` to all concrete `__rtw8852bx_*` implementations.

## Control Flow

Efuse flow casts the logical map to `struct rtw8852bx_efuse`, parses country code, TSSI offsets, RX gain offsets, HCI-specific MAC address location, RFE type, and crystal trim. Phycap flow reads power calibration validity, TSSI trims, thermal trim, PA bias trim, and gain compensation, then power trim writes selected trim values back to RF registers.

Channel flow first programs MAC bandwidth/subcarrier/check-rate registers according to channel width and band. BB channel flow sets SCO/CCK thresholds for 2 GHz, updates central channel and bandwidth controls, disables CCK for 5 GHz, applies RTL8852BT spur CSI tone handling when applicable, masks 5 MHz edge cases, refreshes packet-pop state, and resets BB.

TX power flow programs by-rate, offsets, TX shape, regulatory limits, RU limits, and path-specific power reference differences derived from antenna gain plus SAR. UL TB offset flow validates a signed range, writes enable and 1T/2T offsets into MAC-indexed registers, and clamps the 2T offset.

PMAC packet TX flow selects PLCP/TX parameters, starts or stops packet TX through BB registers, and uses `struct rtw8852bx_bb_pmac_info` fields to distinguish packet, RX, and continuous modes.

BTC flow initializes WL/BT grant and PTA-related registers, sets coexistence priority by map/state, converts BT RSSI through common thresholds, updates BT counters, toggles WL S1 standby, and adjusts WL RX gain/LNA settings.

MAC BB/RF enable flow enables WLAN function blocks, polls readiness, enables BB global reset and RF control, and enables CCK/OFDM blocks. Disable flow gates RF/BB function blocks and polls for safe state.

## Dependencies

The file includes `coex.h`, `debug.h`, `mac.h`, `phy.h`, `reg.h`, `rtw8852b_common.h`, `sar.h`, and `util.h`. It depends on register definitions, core device state, SAR/regulatory helpers, PHY TX power helpers, MAC TX power write helpers, RF read/write helpers, debug categories, BTC structures, and table parser macros such as `DECLARE_PHY_REG3_TBL`.

It also relies on chip ID distinctions such as `RTL8852B` and `RTL8852BT`, channel/rate/regulatory enums, and Linux bitfield/math helpers.

## Integration Points

The exported `rtw8852bx_info` object is consumed through inline wrappers from `rtw8852b_common.h`, primarily by `rtw8852b.c` and RFK code. `__rtw8852bx_read_efuse()` and `__rtw8852bx_read_phycap()` integrate with chip ops during device initialization.

Channel and TX power helpers integrate with generic rtw89 channel switching, regulatory/SAR code, and chip ops. TSSI backup/restore integrates with RFK TSSI alignment in `rtw8852b_rfk.c`. BTC helpers integrate with the coexistence core through chip ops and static coexistence policies.

RX report helpers integrate PHY PPDU parsing with mac80211 RX status frequency/RSSI fields.

## Risks

The efuse map is offset-sensitive and HCI-dependent. Reading the wrong union member for MAC address or misparsing gain/thermal fields would produce valid-looking but incorrect calibration inputs.

Channel and bandwidth control writes are tightly tied to register masks and chip variants. RTL8852B versus RTL8852BT branches must not leak variant-specific spur/BT-share handling into the wrong chip.

TX power calculations combine regulatory, SAR, antenna gain, TSSI, RF/BB power codewords, and signed offsets. Unit mismatches between MAC and BB power units can over-limit or under-limit transmit power.

PMAC and TSSI helpers alter live BB/RF paths and save/restore hardware state. Incomplete restore can leave the device in a test/transmit calibration mode.

BTC routines manipulate grant, priority, gain, and PTA registers shared with coexistence firmware. Incorrect sequencing can degrade Wi-Fi, Bluetooth, or both.

## Test and Build Signals

Build signals include successful export of `rtw8852bx_info`, no type mismatches in the function table initializer, and successful compilation of packed efuse parsing, register table declarations, and SAR/TX power helper calls.

Runtime signals should cover PCIe and USB efuse parsing, phycap power/thermal/PA/gain trim parsing, channel setup for 2 GHz and 5 GHz across supported widths, TX power initialization and limit programming, UL TB offset validation, PMAC packet TX start/stop, TSSI backup/restore around calibration, BTC priority/gain/counter controls, PPDU frequency/RSSI conversion, and BB/RF enable/disable during power transitions.
