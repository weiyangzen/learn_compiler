# Research: sources/linux/drivers/net/wireless/purelifi/plfxlc/mac.c

## Purpose
This file implements the PLFXLC mac80211-facing driver layer. It advertises rates/channels, allocates and registers `ieee80211_hw`, handles TX frame preparation, RX frame delivery, interface lifecycle, BSS/beacon updates, multicast/filter settings, ACK status handling, and simple ethtool statistics.

## Important APIs/Data Structures
Static tables define 2.4 GHz-like channels under `NL80211_BAND_LC` and 12 legacy/OFDM rates. The core state is `struct plfxlc_mac` from `mac.h`, which embeds chip/USB state and mac80211 data. Important functions include `plfxlc_mac_alloc_hw()`, `plfxlc_mac_release_hw()`, `plfxlc_mac_init_hw()`, `plfxlc_op_tx()`, `plfxlc_mac_rx()`, `plfxlc_op_add_interface()`, `plfxlc_op_bss_info_changed()`, and the `plfxlc_ops` `ieee80211_ops` table.

## Control Flow
Allocation creates `ieee80211_hw`, initializes rates/channels/band, hardware flags, interface modes, queue parameters, ACK wait queue, and chip state. TX prepends a `plfxlc_ctrlset`, pads to device alignment rules, queues data frames per station, or submits management/control frames asynchronously. RX parses `rx_status`, computes signal/CRC stats, filters ACKs unless control frames are requested, validates payload length, adds padding if needed, and calls `ieee80211_rx_irqsafe()`. Interface callbacks only support station and adhoc; BSS changes update association state and beacon interval.

## Dependencies
The file depends on mac80211, Ethernet helpers, USB helpers, chip operations, and PLFXLC protocol structures. It assumes USB TX station queues and async write functions from `usb.c`.

## Integration Points
`usb.c` allocates hardware with `plfxlc_mac_alloc_hw()`, registers it, delivers RX buffers through `plfxlc_mac_rx()`, and completes TX through `plfxlc_mac_tx_to_dev()`. `chip.c` uses MAC permanent address helpers. mac80211 calls the `ieee80211_ops` table during interface and data-path operations.

## Risks
ACK handling is noted as inherited logic that may need fixes, and queue draining currently reports status aggressively. TX checks `plhdr` before pushing the control set, so assumptions about SKB data layout are important. Station queue limits stop/wake all queues based on per-station depth. RX station discovery uses hard-coded offsets into 802.11 frames and should be treated cautiously for unusual frame formats.

## Test/Build Signals
Functional signals include `ieee80211_register_hw()` success, visible station/adhoc interface support, TX frames reaching USB, RX frames reaching mac80211, queue stop/wake behavior under load, beacon interval updates in adhoc mode, and ethtool stats for RSSI/CRC errors.
