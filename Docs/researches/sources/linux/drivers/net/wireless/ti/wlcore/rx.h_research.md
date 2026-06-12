# Research: sources/linux/drivers/net/wireless/ti/wlcore/rx.h

## Purpose

`rx.h` defines the firmware RX descriptor ABI, RX buffer bitfields, packet classes, alignment states, rate/status constants, and public RX helper prototypes used by wlcore.

## Important APIs and Data Structures

- `struct wl1271_rx_descriptor` is the packed firmware RX descriptor containing length, status, flags, rate, channel, RSSI, SNR, timestamp, packet class, HLID, and padding length.
- `enum wl_rx_buf_align` describes whether a firmware RX buffer is aligned, unaligned, or padded.
- Packet class constants identify management, data, beacon/probe response, EAPOL, BA event, AMSDU, logger, and unknown packets.
- Bit masks define descriptor flags for band, HT/STBC/A-MPDU, encryption type, RX status codes, buffer size, memory block, unaligned payload, and padded payload.
- Public functions are `wlcore_rx()`, `wl1271_rate_to_idx()`, `wl1271_rx_filter_enable()`, and `wl1271_rx_filter_clear_all()`.

## Control Flow

- This header has no executable control flow. It defines the bitfield contract consumed by `rx.c` and rate mapping implemented in `main.c`.

## Dependencies

- Includes `<linux/bitops.h>` for `BIT()`.
- Function prototypes depend on wlcore forward-visible types such as `struct wl1271`, `struct wl_fw_status`, `struct wl12xx_rx_filter`, and `enum nl80211_band`.
- Descriptor values must match firmware and chip-specific hardware ops.

## Integration Points

- `rx.c` consumes most constants and the descriptor structure while parsing firmware RX data.
- `main.c` provides `wlcore_rate_to_idx()` and uses RX filter helpers for WoWLAN configuration.
- Hardware-specific code uses the buffer alignment and size masks to implement RX buffer extraction.

## Risks

- The packed descriptor layout is an ABI with firmware; changing field order, sizes, or masks would break RX parsing.
- Several masks encode overlapping descriptor layouts. Misusing regular versus aligned buffer size masks can desynchronize aggregate RX reads.
- Packet class and encryption status values are used for policy decisions such as firmware-log routing and decrypt-failure drops.

## Test and Build Signals

- Build checks catch missing type declarations and wrong macro usage.
- Runtime validation comes from correct RX frame delivery, rate index mapping, logger packet handling, and absence of RX parse warnings across wl12xx and wl18xx firmware variants.
