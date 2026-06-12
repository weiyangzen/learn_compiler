# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/rtl8188ee/trx.c

## Purpose

`trx.c` implements RTL8188EE PCI transmit and receive descriptor handling. It translates hardware RX descriptors and PHY status into mac80211 receive status, fills TX descriptors for data and command packets, exposes generic descriptor get/set hooks, checks TX ownership, and kicks hardware queues.

## Important APIs/Data Structures

Public functions are `rtl88ee_rx_query_desc()`, `rtl88ee_tx_fill_desc()`, `rtl88ee_tx_fill_cmddesc()`, `rtl88ee_set_desc()`, `rtl88ee_get_desc()`, `rtl88ee_is_tx_desc_closed()`, and `rtl88ee_tx_polling()`. Internal helpers include RX PHY status parsing, smart-antenna accounting, early-mode content generation, and queue selection. Key structures are `rtl_stats`, `ieee80211_rx_status`, `rtl_tcb_desc`, `rx_fwinfo_88e`, `phy_status_rpt`, TX/RX rings, and descriptor bit accessors from `trx.h`.

## Control Flow

RX handling reads descriptor fields, determines report type, length, errors, rate, bandwidth, HT status, encryption status, TSF, wake matches, and mac80211 flags. When PHY status is present, it parses CCK or OFDM signal metrics, derives RSSI/PWDB/EVM, updates antenna-diversity statistics, and calls `rtl_process_phyinfo()`. TX handling maps the skb to DMA, clears the descriptor, sets first/last segment flags, rate, queue, sequence, RTS/CTS, aggregation, bandwidth, security type, rate fallback, QoS, multicast, MAC ID/rate ID, buffer address, and antenna selection. Command descriptors are simpler beacon-queue H2C packet descriptors. TX polling writes `REG_PCIE_CTRL_REG`.

## Dependencies

It includes rtlwifi core, PCI, base, stats, `reg.h`, `def.h`, `trx.h`, LED, DM, and PHY headers. It depends on mac80211 frame helpers, DMA mapping APIs, endian-safe descriptor helpers, and dynamic-management functions for antenna selection/statistics.

## Integration Points

`sw.c` wires these functions into `rtl_hal_ops` for generic rtlwifi PCI paths. RX output feeds mac80211 via `ieee80211_rx_status`. TX input comes from the generic rtlwifi transmit path and `rtl_get_tcb_desc()`. Firmware reserved-page command sending can use `rtl88ee_tx_fill_cmddesc()`.

## Risks

Descriptor bitfields must exactly match hardware. DMA mapping errors return without descriptor completion and require caller-side handling. RX signal calculations use hardware-specific formulas and can distort roaming/rate decisions if wrong. The robust-management-frame decrypt correction is security-sensitive. Early-mode skb headroom and descriptor offsets must stay consistent.

## Test/Build Signals

Build signals are descriptor helper symbols and mac80211 API compatibility. Runtime signals include successful TX/RX traffic, correct rates and signal values in station statistics, no DMA mapping warnings, working AMPDU/QoS/security traffic, beacon/management transmission, and queue progress after `rtl88ee_tx_polling()`.
