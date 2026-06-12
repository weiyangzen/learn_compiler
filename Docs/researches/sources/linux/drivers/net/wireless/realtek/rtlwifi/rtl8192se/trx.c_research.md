# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/rtl8192se/trx.c

## Purpose
This file implements RTL8192SE PCI transmit and receive descriptor handling. It maps mac80211 queues to firmware queues, parses RX descriptors and PHY status into `rtl_stats`/`ieee80211_rx_status`, fills normal and command TX descriptors, exposes generic descriptor get/set operations, and kicks TX polling.

## Important APIs/Data Structures
- Public APIs: `rtl92se_rx_query_desc`, `rtl92se_tx_fill_desc`, `rtl92se_tx_fill_cmddesc`, `rtl92se_set_desc`, `rtl92se_get_desc`, and `rtl92se_tx_polling`.
- Internal helpers include `_rtl92se_map_hwqueue_to_fwqueue`, `_rtl92se_query_rxphystatus`, and `_rtl92se_translate_rx_signal_stuff`.
- Key structures are `struct rtl_stats`, `struct ieee80211_rx_status`, `struct rtl_tcb_desc`, `struct rx_fwinfo`, `struct phy_sts_cck_8192s_t`, and PCI descriptor words accessed through generated bitfield helpers.

## Control Flow
RX flow reads descriptor fields, rejects CRC/ICV errors, fills mac80211 status, handles decrypted-frame flags including robust management exceptions, maps rates, and optionally parses PHY status for RSSI/EVM/signal quality before returning success. TX flow DMA-maps the SKB, derives bandwidth and sequence information, obtains the TCB descriptor, clears the descriptor, fills first-segment rate, aggregation, protection, bandwidth, security, queue, fallback, and QoS fields, then fills segment and DMA buffer fields. Command descriptors have a separate path for firmware download versus H2C command packets. Descriptor get/set wrappers switch on generic `HW_DESC_*` ids.

## Dependencies
The file depends on rtlwifi core/base/pci/stats headers, chip register and descriptor definitions from `reg.h`/`def.h`, PHY/firmware helpers, and Linux DMA/mac80211 frame helpers.

## Integration Points
`sw.c` registers these functions in `rtl8192se_hal_ops`, so the rtlwifi PCI core calls them for every TX/RX ring operation. Firmware loading uses command descriptors, and mac80211 receives final RX metadata through this parser.

## Risks
DMA mapping failures leave a descriptor unfilled but rely on callers to handle the dropped packet. Descriptor bitfields must match hardware layout exactly. RX signal parsing uses offsets derived from descriptor fields; malformed descriptors or wrong `rx_drvinfo_size`/shift values could misparse packet headers. Security flag handling must preserve IEEE 802.11w robust management behavior.

## Test/Build Signals
Build coverage verifies descriptor helper names and structure fields. Runtime signals are successful packet TX/RX, no descriptor `WARN_ONCE` messages, correct RSSI/rate reporting, working firmware command download, and absence of DMA mapping errors.
