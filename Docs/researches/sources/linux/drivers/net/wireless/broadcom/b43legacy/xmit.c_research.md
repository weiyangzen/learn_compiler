# Research: sources/linux/drivers/net/wireless/broadcom/b43legacy/xmit.c

## Purpose
This file implements b43legacy transmit header generation, PLCP rate encoding/decoding, RX frame conversion to mac80211 metadata, TX status handling, TX suspend/resume dispatch, and a placeholder QoS initializer.

## Important APIs/Data Structures
Public functions include `b43legacy_plcp_get_ratecode_cck`, `b43legacy_plcp_get_ratecode_ofdm`, `b43legacy_generate_plcp_hdr`, `b43legacy_generate_txhdr`, `b43legacy_rx`, `b43legacy_handle_txstatus`, `b43legacy_handle_hwtxstatus`, `b43legacy_tx_suspend`, `b43legacy_tx_resume`, and `b43legacy_qos_init`. It consumes `struct b43legacy_txhdr_fw3`, `struct b43legacy_rxhdr_fw3`, `struct b43legacy_txstatus`, `struct b43legacy_hwtxstatus`, mac80211 `ieee80211_tx_info`, and RX status blocks.

## Control Flow
TX header generation selects the primary and fallback mac80211 rates, fills firmware v3 header fields, computes fallback duration, handles hardware encryption metadata and IV copy, generates PLCP headers, sets PHY/MAC control bits, optionally builds RTS/CTS-to-self frames, and stores a queue cookie. RX strips firmware PLCP/padding, handles hardware-decrypted frames by removing IV/ICV and clearing the protected bit, calculates signal from RSSI/NRSSI state, maps PLCP to rate index, reconstructs timestamps for beacons/monitor mode, sets band/frequency, and hands the skb to `ieee80211_rx_irqsafe`. TX status updates debug stats, ignores intermediate/AMPDU statuses, updates IEEE counters, and dispatches completion to PIO or DMA.

## Dependencies
The file depends on mac80211 helpers, b43legacy PHY/radio state, DMA and PIO completion APIs, encryption key state, debugfs logging, TSF reads, and rate constants from driver headers.

## Integration Points
PIO and DMA TX paths call `b43legacy_generate_txhdr`; PIO/DMA RX paths call `b43legacy_rx`; hardware TX status from interrupts flows through `b43legacy_handle_hwtxstatus`. mac80211 receives all final TX/RX notifications from this layer.

## Risks
Incorrect PLCP or retry accounting directly affects data transmission and rate control. Hardware encryption paths must drop packets when keys disappear to avoid unencrypted leakage. RX buffer length checks protect against malformed firmware data. The source snapshot shows duplicated lines in TX/RX logic, which would be an immediate build signal if not corrected elsewhere.

## Test/Build Signals
Build b43legacy with both PIO and DMA. Runtime tests should cover encrypted TX/RX, key removal during resume, RTS/CTS protection, fallback retry reporting, RX FCS/decrypt errors, monitor/beacon timestamps, and TX suspend/resume for both transport modes.
