# Research: sources/linux/drivers/net/wireless/silabs/wfx/data_rx.h

## Purpose
`data_rx.h` declares the data RX callback used by the HIF receive dispatcher.

## Important APIs/Data Structures
It forward-declares `struct wfx_vif`, `struct sk_buff`, and `struct wfx_hif_ind_rx`, then declares `wfx_rx_cb()`.

## Control Flow
The header enables `hif_rx.c` to pass received firmware RX indications and their SKB payloads into the data RX implementation.

## Dependencies
It deliberately avoids including mac80211 or HIF headers directly, keeping compile dependencies narrow.

## Integration Points
The single integration point is HIF RX to mac80211 data receive conversion.

## Risks
Any signature change must be coordinated with `hif_rx.c` and `data_rx.c`; ownership of the SKB remains important because `wfx_rx_cb()` either submits or frees it.

## Test/Build Signals
Signals include successful compilation of `hif_rx.o` and `data_rx.o` and normal RX data delivery.
