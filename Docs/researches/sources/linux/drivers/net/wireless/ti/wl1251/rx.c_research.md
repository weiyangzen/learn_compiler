# Research: sources/linux/drivers/net/wireless/ti/wl1251/rx.c

## Purpose
`rx.c` implements wl1251 receive-path handling from firmware double buffers into mac80211 SKBs. It reads descriptors and payloads, builds `ieee80211_rx_status`, delivers frames, and acknowledges RX buffers to firmware.

## Important APIs/Data Structures
The public entry point is `wl1251_rx()`. Internal helpers are `wl1251_rx_header()`, `wl1251_rx_status()`, `wl1251_rx_body()`, and `wl1251_rx_ack()`. Core data structures are `struct wl1251_rx_descriptor`, `struct ieee80211_rx_status`, `wl->data_path`, `wl->rx_current_buffer`, and `wl->rx_last_id`.

## Control Flow
`wl1251_rx()` exits unless the device is ON, reads the descriptor from the current RX ring chunk, reads the aligned body, trims the PLCP header and target padding, classifies beacons, fills mac80211 status, submits via `ieee80211_rx_ni()`, then writes the appropriate RX proc interrupt trigger and toggles the current buffer.

## Dependencies
It depends on `io.h` memory/register access, `rx.h` descriptor/flag definitions, `reg.h` trigger registers, `cmd.h` and `acx.h` for TSF retrieval in IBSS beacon handling, and mac80211 RX APIs.

## Integration Points
`main.c` calls `wl1251_rx()` from IRQ work when RX interrupts or firmware counter repair indicate pending data. `init.c` supplies `wl->data_path` ring addresses.

## Risks
RX length and descriptor values are trusted after minimal validation, so corrupted firmware descriptors can affect allocation/read size. The hard-coded payload offset includes descriptor size plus 20 bytes, which is firmware-layout sensitive. IBSS beacon TSF retrieval can fail silently.

## Test/Build Signals
Runtime validation includes RX packets reaching mac80211, valid RSSI/noise survey values, correct beacon handling in IBSS, no packet ID warning churn, and no RX buffer starvation.
