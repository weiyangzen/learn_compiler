# Research: sources/linux/drivers/net/wireless/marvell/libertas/radiotap.h

## Purpose
`radiotap.h` defines the small radiotap headers and frame-control masks used by Libertas monitor-mode RX/TX paths.

## Important APIs/data structures
`struct tx_radiotap_hdr` carries fixed radiotap header, rate, TX power, RTS retries, and data retries. `struct rx_radiotap_hdr` carries fixed radiotap header, flags, rate, and antenna signal. `TX_RADIOTAP_PRESENT` and `RX_RADIOTAP_PRESENT` define present-bit masks. The `IEEE80211_FC_*` constants describe frame-control version, type, subtype, and To/From DS masks.

## Control flow
There is no executable flow. `tx.c` reads a `tx_radiotap_hdr` at the start of monitor-mode transmit packets and later updates retry feedback. `rx.c` prepends an `rx_radiotap_hdr` to monitor-mode received frames.

## Dependencies
It includes `<net/ieee80211_radiotap.h>` for the fixed radiotap header and field IDs. It also relies on packed structure layout.

## Integration points
`rx.c` uses `rx_radiotap_hdr` and `RX_RADIOTAP_PRESENT`; `tx.c` uses `tx_radiotap_hdr`, `TX_RADIOTAP_PRESENT`-compatible fields, and frame-rate conversion.

## Risks
Radiotap layout and present bits must match the actual fields in the structs. Monitor-mode code assumes the TX SKB begins with this exact header size, so malformed packets or layout changes can miscompute packet offsets.

## Test/build signals
Build signals are inclusion by `rx.c` and `tx.c`. Runtime signals include monitor-mode RX packets carrying radiotap rate/signal data and TX feedback updating `data_retries` before echoing the SKB back to the stack.
