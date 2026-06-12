# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/rtl8192se/trx.h

## Purpose
This header declares the RTL8192SE TX/RX descriptor API used by the rtlwifi PCI core and the chip operations table.

## Important APIs/Data Structures
- Declarations cover normal TX descriptor fill, command TX descriptor fill, RX descriptor query, generic descriptor set/get, and TX polling.
- Parameters expose mac80211 objects (`ieee80211_hw`, `ieee80211_hdr`, `ieee80211_tx_info`, `ieee80211_sta`, `ieee80211_rx_status`), rtlwifi metadata (`rtl_stats`, `rtl_tcb_desc`), raw descriptor buffers, queues, and SKBs.

## Control Flow
The header has no runtime flow. It defines the callable surface implemented by `trx.c` and assigned into `rtl8192se_hal_ops` in `sw.c`.

## Dependencies
It requires the relevant mac80211, SKB, and rtlwifi structures to be declared by including translation units, generally through `../wifi.h`, `../pci.h`, and chip headers.

## Integration Points
`sw.c` uses these prototypes when building the HAL ops table. The PCI ring management layer calls these functions to parse RX rings, fill TX rings, and set descriptor ownership/buffer addresses.

## Risks
Prototype drift would break the HAL ops contract. The raw `u8 *` descriptor interface provides no compile-time layout safety, so all callers must pass correctly sized RTL8192SE descriptors.

## Test/Build Signals
Compile success confirms API compatibility with `trx.c` and `sw.c`. Runtime validation comes from normal TX/RX traffic and descriptor ownership transitions on PCI rings.
