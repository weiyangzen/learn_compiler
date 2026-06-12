# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/rtl8192cu/mac.c

## Purpose
This file implements shared RTL8192C MAC operations used by the USB CU driver: chip-version detection, LLT programming, CAM key programming, interrupt control, QoS/EDCA setup, network type setup, retry/rate fallback initialization, and RX PHY-status translation.

## Important APIs/Data Structures
Public APIs include `rtl92c_read_chip_version`, `rtl92c_llt_write`, `rtl92c_init_llt_table`, `rtl92c_set_key`, `rtl92c_get_txdma_status`, `rtl92c_enable_interrupt`, `rtl92c_init_interrupt`, `rtl92c_disable_interrupt`, `rtl92c_set_qos`, `rtl92c_init_driver_info_size`, `rtl92c_set_network_type`, `rtl92c_init_network_type`, `rtl92c_init_adaptive_ctrl`, `rtl92c_init_rate_fallback`, `rtl92c_init_edca_param`, `rtl92c_init_edca`, `rtl92c_init_ampdu_aggregation`, `rtl92c_init_beacon_max_error`, `rtl92c_init_rdg_setting`, `rtl92c_init_retry_function`, `rtl92c_disable_fast_edca`, `rtl92c_set_min_space`, and `rtl92c_translate_rx_signal_stuff`.

## Control Flow
Chip detection reads `REG_SYS_CFG` and related bonding registers, builds a version bitmask, and sets RF path type. LLT initialization writes a linked-list page chain and ring. Security setup maps pairwise/group keys into CAM entries. MAC init helpers program interrupt masks, filters, EDCA registers, AMPDU limits, and retry behavior. RX PHY translation determines whether a packet matches the BSSID/self/beacon, computes CCK or OFDM RSSI/EVM, and forwards PHY info to common processing.

## Dependencies
The file depends on rtlwifi core, PCI/USB/power/CAM/stats helpers, CU register/definition/PHY/RF/DM/TRX headers, and shared RTL8192C firmware definitions.

## Integration Points
`hw.c` calls these routines during MAC initialization, security setup, and rate/filter changes. `sw.c` registers many of them directly in `rtl8192cu_hal_ops`. `trx.c` uses `rtl92c_translate_rx_signal_stuff` for USB RX descriptor handling.

## Risks
Chip-version interpretation controls firmware selection and RF path count. LLT polling failures abort MAC init. CAM entry selection differs for pairwise, group, and WEP keys, so mistakes can break encryption. RX signal math has hardware-specific offsets and can misreport quality if descriptor layouts drift.

## Test/Build Signals
Runtime signals include correct chip-version logs, LLT initialization success, CAM key install/remove under WEP/TKIP/CCMP, RX signal reporting for CCK/HT frames, and functioning EDCA/QoS behavior under traffic.
