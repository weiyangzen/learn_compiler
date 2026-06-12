# Research: sources/linux/drivers/net/wireless/realtek/rtw88/rtw88xxa.c

## Purpose
This file implements common RTL8812A/8821A/8811A-era chip operations for rtw88, especially USB-oriented power sequencing, EFUSE parsing, MAC/BB/RF initialization, channel/band switching, RF reads, RX PHY status extraction, TX power programming, false-alarm counters, IQK helpers, power tracking, and CCK packet-detection tuning.

## Important APIs/Data Structures
- Exported chip operations include `rtw88xxa_efuse_grant()`, `rtw88xxa_read_efuse()`, `rtw88xxa_power_on()`, `rtw88xxa_power_off()`, `rtw88xxa_phy_read_rf()`, `rtw88xxa_set_channel()`, `rtw88xxa_query_phy_status()`, `rtw88xxa_set_tx_power_index()`, `rtw88xxa_false_alarm_statistics()`, IQK backup/restore/config helpers, `rtw88xxa_phy_pwrtrack()`, and `rtw88xxa_phy_cck_pd_set()`.
- It consumes `struct rtw88xxa_efuse`, `struct rtw_efuse`, `struct rtw_hal`, `struct rtw_dm_info`, chip `struct rtw_chip_info`, page/RQPN tables, and the Jaguar PHY status report format.
- `rtw88xxa_txscale_tbl` maps swing indexes to BB TX scale register values.

## Control Flow
EFUSE flow grants access, casts the logical EFUSE map to `struct rtw88xxa_efuse`, derives PA/LNA/RFE/USB/NSS capabilities, copies power tables, and currently supports MAC address extraction for USB HCI. Power-on flow performs HCI setup, optional reset, power sequence parsing, LLT/FIFO/queue setup, firmware download, MAC table loading, queue/boundary initialization, WMAC/EDCA/beacon setup, interface configuration, PHY table loading, initial band switch, security/register setup, PHY init, coexistence setup, and HCI start. Channel flow detects band changes, updates RFE/band registers, writes RF channel and bandwidth, fixes 8812A spur cases, and updates RF bandwidth. Dynamic-management flow reads PHY status into RSSI/power fields, updates TX power by rate section and RF path, resets false-alarm counters, and adjusts thermal power tracking.

## Dependencies
The implementation depends on common rtw88 subsystems: register accessors, HCI operations, power-sequence parser, firmware download, table loader, PHY helpers, security registers, coexistence, beamforming headers, EFUSE helpers, and USB-private state. It also depends heavily on register definitions from `reg.h` and chip tables referenced through `rtwdev->chip`.

## Integration Points
The file is consumed through chip operation tables for 88xxA devices. It bridges common mac80211-facing rtw88 code to low-level MAC/BB/RF programming and to USB transport assumptions, including `rtw_get_usb_priv()` usage in power paths. It also feeds DM statistics used by rate/power algorithms and depends on `rtw_phy_set_tx_power_level()` after SAR or thermal changes.

## Risks
Power-on/off ordering is register-sensitive; failures around firmware completion, LLT setup, HCI start, or RF reset can leave partially initialized hardware. EFUSE interpretation has product-specific workarounds, so incorrect RFE/antenna/NSS detection can break RF paths or VHT capability advertisement. Many routines assume valid RF path counts and chip IDs. Channel and spur workarounds are hardware-generation specific and regressions can be band/channel selective.

## Test/Build Signals
Build should show exported symbols resolving for RTL8812A/8821A chip modules. Runtime signals include successful firmware download, table loading, association on 2.4/5 GHz, RF path/NSS detection logs, stable channel switching across 20/40/80 MHz, sane RSSI/false-alarm counters, TX power table writes, thermal power tracking, and clean power cycle/suspend paths.
