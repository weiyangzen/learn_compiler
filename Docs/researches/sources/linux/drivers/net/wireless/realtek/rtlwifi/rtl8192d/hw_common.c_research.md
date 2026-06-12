# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/rtl8192d/hw_common.c

## Purpose
This file implements shared RTL8192D hardware services: beacon TX control, generic hardware register get/set dispatch, LLT writes, hardware security enablement, EEPROM/EFUSE parsing, rate table or firmware rate-mask updates, channel access settings, GPIO radio state checks, and CAM key programming.

## Important APIs/Data Structures
Exports include `rtl92d_stop_tx_beacon`, `rtl92d_resume_tx_beacon`, `rtl92d_get_hw_reg`, `rtl92d_set_hw_reg`, `rtl92d_llt_write`, `rtl92d_enable_hw_security_config`, `rtl92d_set_qos`, `rtl92d_read_eeprom_info`, `rtl92d_update_hal_rate_tbl`, `rtl92d_update_channel_access_setting`, `rtl92d_gpio_radio_on_off_checking`, and `rtl92d_set_key`. Key internal data includes `struct txpower_info`, EFUSE arrays for channel power, `struct rtl92d_rate_mask_h2c`, `struct rtl_efuse`, `struct rtl_hal`, and CAM constants.

## Control Flow
Generic `set_hw_reg` dispatches many mac80211 hardware variables into register writes or firmware H2C calls. EEPROM flow reads chip version, boot source, adapter information, MAC/PHY mode, TX power tables, channel plan, and thermal/calibration deltas from EFUSE. Rate update flow either writes ARFR registers directly or constructs a firmware RA-mask payload based on wireless mode, MCS masks, RSSI level, bandwidth, SMPS, and MAC ID. Key setup maps Linux encryption algorithms to CAM values, chooses default/group/pairwise entries, and adds or deletes CAM entries.

## Dependencies
The file depends on rtlwifi common infrastructure (`wifi.h`, `base.h`, `cam.h`, `efuse.h`, `pci.h`, `regd.h`) and RTL8192D register, definition, DM, firmware, hardware, and PHY headers. It uses Linux 802.11 station capability structures and endian bitfield helpers.

## Integration Points
PCI-specific `rtl8192de/hw.c` delegates common variables to these helpers and calls EEPROM, security, power, rate, beacon, and CAM routines during initialization and link changes. `phy_common.c` supplies channel-group helpers used in TX power parsing. `fw_common.c` supplies H2C for RA masks and power commands.

## Risks
EFUSE parsing has many hardware-specific offsets and defaults; bad defaults or channel mapping can create incorrect regulatory power. Rate-mask construction has separate paths for station/AP/adhoc and PCI/USB context. GPIO radio state uses locks and power-state flags that must not race with IPS or init. CAM entry allocation differs by AP/station/group keys, so key-index mistakes affect security.

## Test/Build Signals
Build should validate register symbols, CAM helpers, and mac80211 API use. Runtime signals include successful EFUSE read logs, correct MAC address, stable TX power by channel, valid rate adaptation, working hardware crypto where enabled, correct RF-kill behavior, and successful association with encrypted networks.
