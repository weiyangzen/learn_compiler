# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/iwl-utils.c

## Purpose
`iwl-utils.c` contains shared utility routines for TX segmentation and signal/noise averaging. Its TSO helper adapts large TCP packets for A-MSDU subframe grouping, and its dBm averaging helper computes a linear-space average for negative dBm measurements.

## Important APIs/Data Structures
- `iwl_tx_tso_segment()` is available under `CONFIG_INET` and produces a queue of segmented SKBs.
- `iwl_average_neg_dbm()` averages unsigned negative-dBm samples and returns signed dBm.
- Static `iwl_div_by_db()` performs fixed-point attenuation by decibel steps using a lookup table.

## Control Flow
`iwl_tx_tso_segment()` temporarily scales `gso_size` by `num_subframes`, calls `skb_gso_segment()`, restores the original GSO metadata, consumes the original skb if segmentation returned replacements, fixes control buffers, IPv4 IDs, checksum/QoS A-MSDU flags for final short segments, and queues each segmented skb. `iwl_average_neg_dbm()` skips `0xff` invalid samples, accumulates values in a common dBm base with 16.16 factors, divides by count, then normalizes back to a signed dBm result.

## Dependencies
It depends on GSO networking helpers, IP/TCP headers, IEEE80211 header helpers, and iwl export/debug macros. `CONFIG_INET` gates the TSO implementation.

## Integration Points
TX paths can call `iwl_tx_tso_segment()` before building firmware TX commands for A-MSDU offload. Measurement/reporting paths can call `iwl_average_neg_dbm()` when combining multiple negative dBm readings.

## Risks
TSO segmentation mutates skb GSO fields and consumes the original skb when replacements are produced; callers must not reuse consumed SKBs. Error paths return `-ENOMEM` or other `skb_gso_segment()` errors. The dBm average returns `0` when no valid samples exist, representing a high noise level rather than a true average.

## Test/Build Signals
Build signals differ with `CONFIG_INET`; without it, the header provides a warning stub. Runtime signals include correct TCP segmentation, valid IPv4 checksum/id adjustments, no leaked SKBs, and plausible averaged dBm values for mixed valid/invalid inputs.
