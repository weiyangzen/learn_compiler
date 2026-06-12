# Research: sources/linux/drivers/net/wireless/broadcom/b43/xmit.c

## Purpose
`xmit.c` implements b43 TX/RX packet translation between mac80211 buffers and Broadcom firmware-visible descriptors. It builds firmware TX headers, generates PLCP headers and rate encodings, converts RX metadata into `ieee80211_rx_status`, dispatches TX status completion to DMA or PIO backends, and provides TX suspend/resume wrappers.

## Important APIs and Data Structures
- `b43_generate_txhdr()` fills `struct b43_txhdr` for firmware header formats `B43_FW_HDR_598`, `B43_FW_HDR_410`, and `B43_FW_HDR_351`.
- `b43_generate_plcp_hdr()`, `b43_plcp_get_ratecode_cck()`, and `b43_plcp_get_ratecode_ofdm()` translate b43 rate constants into CCK/OFDM PLCP fields.
- `b43_rx()` consumes `struct b43_rxhdr_fw4` plus an SKB and publishes frames through `ieee80211_rx_ni()`.
- `b43_handle_txstatus()` and `b43_fill_txstatus_report()` translate `struct b43_txstatus` into mac80211 status and backend completion.
- Internal helpers include the legacy-rate PHY control table, fallback-rate calculation, and RSSI post-processing for different radio/PHY revisions.

## Control Flow
TX starts with the backend passing an SKB, mac80211 TX info, and cookie to `b43_generate_txhdr()`. The function selects the primary and fallback rates, writes PHY rate codes, duration fallback, encryption IV/key fields, data and fallback PLCP headers, RTS/CTS frames when requested, antenna bits, MAC control bits, and optional PHY control word 1 values for LP/N/HT PHYs. It returns `-ENOKEY` rather than sending plaintext when a configured hardware key is temporarily unavailable.

RX starts in `b43_rx()`: it parses firmware-specific header fields, records FCS/PLCP/decrypt failures, strips padding and the PLCP header from the SKB, maps firmware key indexes, computes signal strength, derives `rate_idx`, reconstructs beacon/monitor timestamps, maps channel metadata to band/frequency, copies status into `IEEE80211_SKB_RXCB`, and hands the SKB to mac80211. Invalid or undersized frames are freed.

TX status handling first logs debugfs state, ignores intermediate and AMPDU statuses, updates IEEE counters, then dispatches to PIO or DMA completion. `b43_fill_txstatus_report()` clears and rebuilds mac80211 retry status, splitting attempts across primary and fallback rates when hardware exceeded the saved retry limit.

## Dependencies
This file depends on b43 core definitions from `xmit.h` and `main.h`, PHY helpers from `phy_common.h`, and backend hooks from `dma.h` and `pio.h`. It also relies heavily on mac80211 helpers for rates, RTS/CTS generation, TKIP phase-one keys, frame duration, RX status flags, and TX status accounting.

## Integration Points
- DMA and PIO TX paths call `b43_generate_txhdr()` and consume cookies written into firmware-format unions.
- DMA/PIO completion paths are called through `b43_handle_txstatus()`.
- Debugfs observes TX status through `b43_debugfs_log_txstat()`.
- PHY power maintenance is triggered by `b43_phy_txpower_check()` after final TX status.
- RX delivery is integrated directly with mac80211 through `ieee80211_rx_ni()`.

## Risks
Firmware header layout selection must match `dev->fw.hdr_format`; missing or incorrect cases would corrupt descriptors. Rate-table ordering is coupled to PLCP-to-index decoding. Encryption handling is security-sensitive because a missing key must drop frames. RSSI conversion and channel reconstruction contain PHY/revision-specific behavior that can misreport signal or frequency. TX retry accounting depends on `rates[0].count` being overwritten during header generation and preserved during status conversion.

## Test/Build Signals
Compile coverage should include `drivers/net/wireless/broadcom/b43/xmit.o` with mac80211, DMA, and PIO headers available. Useful runtime signals are successful association and traffic, correct RX rates/frequencies in monitor captures, no plaintext leakage when keys are reconfigured, valid TX status/retry reporting, and absence of underrun/debug warnings in RX paths.
