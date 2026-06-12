# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/rtl8192de/trx.c

## Purpose
`trx.c` fills RTL8192DE PCI transmit descriptors, command descriptors, descriptor ownership checks, and TX polling triggers. It translates mac80211 TX metadata into the hardware descriptor bitfields declared in `trx.h`.

## Important APIs and Data Structures
The exported APIs are `rtl92de_tx_fill_desc()`, `rtl92de_tx_fill_cmddesc()`, `rtl92de_is_tx_desc_closed()`, and `rtl92de_tx_polling()`. Static helpers map frames to firmware queues and fill early-mode content. Important data includes `struct rtl_tcb_desc`, `struct ieee80211_tx_info`, `struct ieee80211_sta`, `struct sk_buff`, `struct tx_desc_92d`, PCI TX rings, and descriptor setter macros from shared TRX code.

## Control Flow
Normal data TX enters `rtl92de_tx_fill_desc()`. It determines 40 MHz capability from station/AP/adhoc state, asks shared code for the TCB descriptor, optionally reserves early-mode bytes, DMA-maps the skb, clears the descriptor, handles first/last segment state, clamps CCK rates away on 5 GHz, programs data/RTS rates, aggregation, RTS/CTS, bandwidth/sideband, sequence, security type, queue select, fallback policy, RDG, buffer length/address, rate ID, MAC ID, QoS, firmware LPS hardware sequence, and fragmentation flags.

Command TX enters `rtl92de_tx_fill_cmddesc()`, DMA-maps the skb, creates a beacon-queue descriptor, selects 1 Mbps on 2.4 GHz or 6 Mbps on 5 GHz, sets fixed rate and ownership, and emits debug data. `rtl92de_is_tx_desc_closed()` reads the OWN bit from the current ring entry. `rtl92de_tx_polling()` writes the PCI control register bit for the selected queue.

## Dependencies
The file includes rtlwifi core, PCI, base, stats, shared RTL8192D register/definition/PHY/TRX headers, and local PHY/TRX/LED headers. It depends on DMA mapping APIs, descriptor setter/getter macros, mac80211 frame helpers, and PCI ring structures.

## Integration Points
`sw.c` wires these functions into `rtl_hal_ops` as `fill_tx_desc`, `fill_tx_cmddesc`, `is_tx_desc_closed`, and `tx_polling`. PHY state set by `phy.c`, especially `current_bandtype`, changes legal rate selection. Power-save state affects non-QoS hardware sequence handling.

## Risks
DMA mapping failures return after logging but leave TX handling to the caller, so caller cleanup expectations matter. Descriptor bitfield mistakes can cause stuck TX, wrong rate, broken encryption offload, or invalid aggregation. The 5 GHz CCK clamp is required for legal rate programming. Early-mode skb headroom assumptions are important because the function pushes bytes before DMA mapping.

## Test and Build Signals
Build signals include descriptor macro and PCI structure compatibility. Runtime signals include successful data and management TX, working AMPDU, no DMA mapping errors, descriptor OWN bits clearing, and queue polling moving frames out of all active TX queues.
