# Research: sources/linux/drivers/net/wireless/silabs/wfx/hif_tx_mib.c

## Purpose
`hif_tx_mib.c` provides typed wrappers for reading and writing WF200 firmware MIBs.

## Important APIs/Data Structures
Functions configure output power, beacon wakeup period, RCPI/RSSI thresholds, counters, MAC address, RX and beacon filters, operational power mode, template frames, MFP, Block Ack policy, association mode, TX retry policy, keepalive, ARP filtering, multi-TX confirmations, U-APSD, ERP protection, slot time, WEP default key, and RTS threshold.

## Control Flow
Each wrapper builds a small packed MIB structure, converts integer fields to firmware endian/units, validates basic limits where needed, and calls `wfx_hif_write_mib()` or `wfx_hif_read_mib()`. Counter reads select legacy or extended MIB IDs based on firmware API version.

## Dependencies
It depends on `wfx.h`, `hif_tx.h`, `hif_api_mib.h`, SKBs for template frames, and Ethernet helpers for MAC address copying.

## Integration Points
Called by `main.c`, `sta.c`, `scan.c`, `debug.c`, and `data_tx.c` to apply runtime mac80211 state to firmware.

## Risks
Unit conversions are subtle: TX power is tenths of dBm, RSSI thresholds are RCPI-like values, and RTS disabled maps to `0xFFFF`. Template-frame code temporarily pushes into SKB headroom, requiring suitable headroom.

## Test/Build Signals
Signals include successful MIB confirmations, debug counter reads, scan power restoration, AP beacon/probe templates, PM/U-APSD transitions, and TX retry-policy uploads.
