# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/rtl8192ee/trx.c

## Purpose
This file implements RTL8192EE transmit and receive descriptor handling for the PCI data path. It translates hardware RX descriptors into mac80211 RX status, calculates PHY signal metrics, fills TX descriptors and buffer descriptors for DMA, manages descriptor ring pointers, and exposes descriptor get/set helpers used by the rtlwifi PCI core.

## Important APIs and Data Structures
- `rtl92ee_rx_query_desc()` parses RX descriptor fields, sets `rtl_stats` and `ieee80211_rx_status`, handles decryption flags, maps rates, and invokes PHY status translation when present.
- `_rtl92ee_query_rxphystatus()` decodes CCK/OFDM PHY status into RSSI, PWDB, EVM, signal quality, and dynamic-management counters.
- `rtl92ee_tx_fill_desc()` maps an skb for DMA and fills TX descriptor fields such as queue selection, rate, RTS/CTS, AMPDU, bandwidth, encryption, MAC ID, rate ID, sequence, BMC, and TX report metadata.
- `rtl92ee_pre_fill_tx_bd_desc()` fills PCI TX buffer descriptors, including 64-bit DMA address support and early-mode size accounting.
- `rtl92ee_set_desc()`, `rtl92ee_get_desc()`, `rtl92ee_is_tx_desc_closed()`, `rtl92ee_get_available_desc()`, and `rtl92ee_rx_desc_buff_remained_cnt()` bridge common rtlwifi descriptor operations to 8192EE ring registers.

## Control Flow
RX starts by reading descriptor flags and lengths, then builds mac80211 status. If PHY status is present, the code locates driver info in the skb, identifies whether the frame matches the current BSSID or local address, and updates signal statistics before mac80211 consumes the packet. TX starts by deriving a `rtl_tcb_desc`, optionally reserving early-mode bytes, DMA-mapping the skb, filling buffer descriptors, then programming the hardware descriptor and advancing queue write pointers through `rtl92ee_set_desc(HW_DESC_OWN)`.

## Dependencies
The file depends on rtlwifi shared headers for skb metadata, PCI rings, stats, and common helpers such as `rtl_get_tcb_desc()`, `rtl_process_phyinfo()`, `rtlwifi_rate_mapping()`, `rtl_set_tx_report()`, and `calc_fifo_space()`. It depends on 8192EE `reg.h`, `def.h`, `phy.h`, `dm.h`, `fw.h`, and `trx.h` for register offsets, rates, queue constants, and descriptor bitfield helpers.

## Integration Points
`sw.c` registers these functions in `rtl8192ee_hal_ops` as RX/TX callbacks. The PCI core uses them when preparing RX buffers, filling TX packets, sending firmware command packets, checking ring availability, and recycling descriptors. Dynamic-management code consumes RX signal fields and counters updated here.

## Risks
Descriptor bit offsets and DMA address programming are hardware-sensitive. DMA mapping failures currently only log and return, so callers must tolerate an unfilled descriptor path. Early-mode insertion mutates the skb headroom and must stay aligned with descriptor offsets. RX header pointers assume descriptor sizes and buffer shifts are sane; malformed descriptors could produce bad metadata. `rtl92ee_tx_polling()` is empty, so command or data polling must be handled elsewhere or by hardware ring-pointer writes.

## Test and Build Signals
Build signals include successful use of all inline descriptor helpers in `trx.h` and callback linkage through `sw.c`. Runtime signals include valid RX rates/signal levels, no DMA mapping errors, advancing TX/RX ring pointers, correct encrypted-frame flags, working beacon/management queue selection, and no descriptor ownership stalls under traffic.
