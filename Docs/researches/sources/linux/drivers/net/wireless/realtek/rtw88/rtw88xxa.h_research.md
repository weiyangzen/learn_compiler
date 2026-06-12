# Research: sources/linux/drivers/net/wireless/realtek/rtw88/rtw88xxa.h

## Purpose
This header defines the shared 88xxA hardware ABI used by RTL8812A/8821A/8811A support: EFUSE map layouts, beacon timing constants, Jaguar PHY status descriptor fields, RF bandwidth masks, and prototypes for common chip operations implemented in `rtw88xxa.c`.

## Important APIs/Data Structures
- `struct rtw8821au_efuse`, `struct rtw8812au_efuse`, and `struct rtw88xxa_efuse` describe the 512-byte logical EFUSE layout, including tx power index tables, board options, PA/LNA types, country code, and USB MAC address variants.
- `struct rtw_jaguar_phy_status_rpt` and `RTW_JGRPHY_*` masks define PHY status parsing fields for gain, channel, CCK quality, OFDM PWDB, CFO, EVM, SNR, CSI, and antenna indicators.
- Function prototypes expose EFUSE, power, RF, channel, PHY status, TX power, false-alarm, IQK, power-tracking, and CCK-PD helpers.

## Control Flow
The header has no runtime flow. It constrains downstream parsing/control flow by fixing packed layouts and bit masks used when raw EFUSE or PHY-status bytes are cast into C structures.

## Dependencies
It includes `<asm/byteorder.h>` and `reg.h`, and it relies on rtw88 core types such as `struct rtw_dev`, `struct rtw_rx_pkt_stat`, `enum rtw_rf_path`, `struct rtw_pwr_seq_cmd`, and `struct rtw_txpwr_idx` being available through included/common headers.

## Integration Points
Chip-specific modules include this header to access common 88xxA operations. RX descriptor processing calls `rtw88xxa_query_phy_status()` through chip ops, power management calls `power_on`/`power_off`, and RF calibration code uses the IQK helpers.

## Risks
Packed EFUSE and PHY layouts are hardware ABI. Any offset, size, or mask error silently corrupts board capability detection or RX metrics. The `static_assert(sizeof(struct rtw88xxa_efuse) == 512)` is an important guard against accidental layout drift.

## Test/Build Signals
Build signals include successful `static_assert` checks and prototype consistency with `rtw88xxa.c`. Runtime signals are correct EFUSE parsing, RSSI/SNR/EVM reporting, and channel/power operations on 88xxA devices.
