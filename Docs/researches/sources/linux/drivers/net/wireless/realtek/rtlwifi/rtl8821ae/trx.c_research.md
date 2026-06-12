# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/rtl8821ae/trx.c

## Purpose
`trx.c` implements RTL8821AE PCI transmit and receive descriptor handling. It parses RX descriptors and PHY status into mac80211 receive status/statistics, fills TX descriptors for data and command frames, handles early-mode aggregation metadata, maps bandwidth/subcarrier fields, and exposes generic descriptor get/set operations.

## Important APIs/data structures
- RX path:
  - `rtl8821ae_rx_query_desc()`
  - `query_rxphystatus()`
  - `translate_rx_signal_stuff()`
  - `rtl8821ae_get_rxdesc_is_ht()`
  - `rtl8821ae_get_rxdesc_is_vht()`
  - `rtl8821ae_get_rx_vht_nss()`
- TX path:
  - `rtl8821ae_tx_fill_desc()`
  - `rtl8821ae_tx_fill_cmddesc()`
  - `rtl8821ae_insert_emcontent()`
  - `_rtl8821ae_map_hwqueue_to_fwqueue()`
  - `rtl8821ae_bw_mapping()`
  - `rtl8821ae_sc_mapping()`
- Descriptor operations:
  - `rtl8821ae_set_desc()`
  - `rtl8821ae_get_desc()`
  - `rtl8821ae_is_tx_desc_closed()`
  - `rtl8821ae_tx_polling()`
- Shared structures:
  - `struct rtl_stats`
  - `struct rtl_tcb_desc`
  - `struct ieee80211_rx_status`
  - descriptor layouts and inline accessors from `trx.h`.

## Control flow
- RX descriptor query extracts packet length, driver-info size, shift, CRC/ICV, rate, bandwidth, HT/VHT flags, NSS, timestamp, MAC ID, encryption status, and WoWLAN wake-match bits from the hardware descriptor.
- It maps hardware rate/bandwidth flags into mac80211 `rx_status`, marks CRC failures, sets HT/VHT/short-GI fields, handles hardware-decrypted frames while excluding robust management frames, and calls `translate_rx_signal_stuff()` when PHY status is present.
- PHY status parsing has separate CCK and OFDM/HT/VHT paths. CCK uses AGC report fields and hardware-type-specific formulas; non-CCK records per-RF-path RSSI, SNR, CFO, EVM, PWDB, signal quality, and antenna selections before calling common PHY info smoothing.
- TX descriptor filling first derives a `rtl_tcb_desc`, optionally pushes early-mode bytes, DMA-maps the skb, clears descriptor content, programs rate, sequence, AMPDU, RTS/CTS, bandwidth, subcarrier, security, queue, fallback, RDG, MAC ID, buffer address, fragment flags, and antenna selection.
- Command descriptors use a simpler 1 Mbps, no-fallback, hardware-sequence setup and set OWN immediately.
- `rtl8821ae_tx_polling()` kicks the PCIe control register for the selected queue, with beacon queue using bit 4.

## Dependencies
- Common rtlwifi PCI/base/statistics helpers and hardware operations.
- mac80211 frame helpers, SKB metadata, RX status encoding, and DMA mapping.
- RTL8821AE register/rate constants from `reg.h` and `def.h`.
- DM/PHY/FW helpers such as `rtl_get_tcb_desc()`, `rtl_set_tx_report()`, `rtl8821ae_dm_set_tx_ant_by_tx_info()`, and `rtl_process_phyinfo()`.

## Integration points
- Registered in `sw.c` through HAL ops: `fill_tx_desc`, `fill_tx_cmddesc`, `query_rx_desc`, `set_desc`, `get_desc`, `is_tx_desc_closed`, and `tx_polling`.
- PCI TX ring code uses descriptor get/set functions and polling.
- RX delivery code depends on `rtl8821ae_rx_query_desc()` to populate `rtl_stats` and mac80211 status before passing frames upward.
- Common statistics code consumes fields populated by PHY-status parsing.

## Risks
- `rtl8821ae_tx_fill_desc()` returns on DMA mapping failure without freeing or status-completing the skb in this function; callers must handle such cases.
- Descriptor field bit positions must exactly match hardware. Inline helper mismatch would silently corrupt TX/RX behavior.
- RX signal parsing uses hardware-type-specific magic formulas and assumes descriptor/PHY status layout alignment.
- `rx_status->signal = recvsignalpower + 10` applies a fixed adjustment that affects user-visible signal strength.
- Early-mode handling mutates the skb headroom with `skb_push()` and assumes available headroom and descriptor offset consistency.
- `rtl8821ae_is_tx_desc_closed()` ignores the passed `index` and checks `ring->idx`, which is sensitive to ring-management assumptions.

## Test/build signals
- Build coverage requires descriptor structs/accessors in `trx.h` to match all field uses.
- Runtime TX validation includes successful DMA mapping, descriptor OWN transitions, queue polling, and no stuck TX rings.
- Runtime RX validation includes clean frame reception, correct rate/bandwidth reporting, signal quality/RSSI updates, and WoWLAN wake-match debug paths.
- Debug components `COMP_RXDESC` and `COMP_SEND` expose descriptor parsing and transmit setup traces.
