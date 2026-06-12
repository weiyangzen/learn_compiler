# Research: sources/linux/drivers/net/wireless/ti/wl1251/rx.h

## Purpose
`rx.h` defines the wl1251 firmware RX descriptor format, RX flags, alignment helpers, RSSI bounds, and the public RX processing entry point.

## Important APIs/Data Structures
The central structure is `struct wl1251_rx_descriptor`, a packed firmware descriptor containing timestamp, length, flags, packet type, rate, modulation/preamble, channel/band, RSSI, RCPI, and SNR. Macros include `WL1251_RX_ALIGN()`, `PLCP_HEADER_LENGTH`, `RX_DESC_VALID_FCS`, `RX_DESC_ENCRYPTION_MASK`, `RX_DESC_MIC_FAIL`, and `RX_DESC_DECRYPT_FAIL`.

## Control Flow
The header contains no executable flow, but its comments document the firmware/host double-buffer RX protocol: target interrupts, host reads one buffer, host triggers an interrupt back, and target reuses the buffer.

## Dependencies
It includes `linux/bitops.h` and `wl1251.h`. Consumers depend on `reg.h` for trigger registers and on mac80211 rate/status mapping in `rx.c`.

## Integration Points
`rx.c` interprets every descriptor field defined here. `wl1251.h` stores an allocated `struct wl1251_rx_descriptor *rx_descriptor` reused by IRQ processing.

## Risks
The structure is packed and firmware ABI-sensitive; field reordering or type changes would break RX parsing. Rate values include ambiguity between 1 Mbps and 12 Mbps, requiring `mod_pre` inspection.

## Test/Build Signals
Build checks structure visibility. Runtime signs are correct frame lengths, correct rate indexes reported to mac80211, CRC/MIC/decrypt flags behaving as expected, and successful alternating RX buffer acknowledgments.
