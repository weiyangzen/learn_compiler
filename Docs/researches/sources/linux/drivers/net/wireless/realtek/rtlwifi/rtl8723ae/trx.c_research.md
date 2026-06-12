# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/rtl8723ae/trx.c

## Purpose
`trx.c` implements RTL8723AE transmit and receive descriptor handling. It decodes RX descriptors into rtlwifi/mac80211 status, translates PHY status into RSSI/EVM/signal quality, fills TX and firmware command descriptors, provides generic descriptor get/set helpers, checks TX ownership, and triggers PCIe TX polling.

## Important APIs and Data Structures
- RX path: `rtl8723e_rx_query_desc()`, `translate_rx_signal_stuff()`, and `_rtl8723e_query_rxphystatus()`.
- TX path: `rtl8723e_tx_fill_desc()` and `rtl8723e_tx_fill_cmddesc()`.
- Descriptor helpers: `rtl8723e_set_desc()`, `rtl8723e_get_desc()`, `rtl8723e_is_tx_desc_closed()`, and `rtl8723e_tx_polling()`.
- Uses descriptor bit macros for RTL8723E TX/RX descriptors and status structures such as `struct rtl_stats`, `struct rx_fwinfo_8723e`, `struct tx_desc_8723e`, and `struct rtl_tcb_desc`.

## Control Flow
RX handling starts in `rtl8723e_rx_query_desc()`: descriptor fields populate `struct rtl_stats`, mac80211 `rx_status` frequency/band/flags/rate/mactime, and decryption status. If PHY status is present, it locates driver info in the SKB and calls `translate_rx_signal_stuff()`. That helper identifies the 802.11 header, determines BSSID match, packet-to-self, and beacon status, then calls `_rtl8723e_query_rxphystatus()` and shared `rtl_process_phyinfo()`.

`_rtl8723e_query_rxphystatus()` has separate CCK and OFDM/HT paths. The CCK path derives receive power from AGC reports, adjusts PWDB, and computes signal quality from SQ reports. The OFDM/HT path computes per-path RSSI, SNR, PWDB, EVM, MIMO signal quality, and signal strength.

TX handling maps beacon/management/control/data frames to firmware queue selectors, DMA-maps the SKB, gathers TCB data, clears the descriptor, and fills rate, segmentation, RTS/CTS, bandwidth, encryption, queue, aggregation, rate fallback, RDG, buffer address, rate-id/MACID, sequence, and multicast/broadcast fields. Command descriptors use a simpler fixed 1 Mbps/beacon-queue setup and set OWN immediately.

Generic descriptor set/get helpers switch on descriptor names for TX or RX and call generated descriptor accessors. TX closed checks read the current ring descriptor's OWN bit. TX polling writes `REG_PCIE_CTRL_REG`, with beacon queue using bit 4 and other queues using bit positions based on queue ID.

## Dependencies
- Includes rtlwifi core headers `../wifi.h`, `../pci.h`, `../base.h`, and `../stats.h`.
- Uses local `reg.h`, `def.h`, `phy.h`, `trx.h`, and `led.h`.
- Depends on descriptor accessor macros/types from the local TRX definitions and rtlwifi common code.
- Uses Linux DMA mapping and mac80211 RX/TX status conventions.

## Integration Points
- `sw.c` wires TX/RX/descriptor/polling functions into `rtl_hal_ops`.
- `hw.c` programs DMA ring base registers and queue settings that these descriptors feed.
- mac80211 TX info, station capabilities, and SKBs are converted here into hardware descriptors.
- RX signal information feeds rtlwifi dynamic management through `rtl_process_phyinfo()`.

## Risks
- DMA mapping failure returns without filling a descriptor; callers must handle the incomplete descriptor path.
- The function ignores the `index` argument in `rtl8723e_is_tx_desc_closed()` and checks `ring->idx`, which may be intentional but is worth care during ring changes.
- Descriptor field packing is hardware-specific; wrong rate, queue, segmentation, or security bits can break TX.
- RX decrypted handling has special robust-management-frame logic; changing it can affect IEEE 802.11w behavior.
- Signal calculations use chip-specific AGC/EVM formulas and magic offsets.

## Test and Build Signals
- Build validates descriptor accessor availability and mac80211 API fields.
- Runtime validation includes RX rate/RSSI reporting, CRC/decryption flags, HT 20/40 status, TX data/management/control frames, AMPDU, RTS/CTS, hardware crypto, command/beacon descriptors, and TX queue polling.
