# Research: sources/linux/drivers/net/wireless/ath/ath9k/mac.h

## Purpose

`mac.h` defines the MAC descriptor formats, status structures, TX/RX error flags, queue types, queue configuration structures, RX filter bits, rate-series format, aggregate metadata, key types, and prototypes for the register-level MAC APIs implemented by `mac.c` and related hardware code.

## Important APIs and Data Structures

- `struct ath_tx_status` is the software TX completion status with timestamp, sequence, retry counts, RSSI, queue, descriptor id, TID, BA bitmap, EVM, and duration.
- `struct ath_rx_status` is the software RX status with length, timestamp, error flags, PHY error, RSSI chains, key index, rate, antenna, aggregation flags, EVM, encoding flags, and bandwidth.
- `struct ath_htc_rx_status` is the big-endian HTC RX status variant.
- `struct ath_desc` is the generic packed/aligned DMA descriptor wrapper.
- `struct ar5416_desc` maps AR5416 TX/RX descriptor control and status words.
- `enum ath9k_phyerr`, `enum ath9k_tx_queue`, `enum ath9k_tx_queue_flags`, `enum ath9k_rx_filter`, `enum aggr_type`, and `enum ath9k_key_type` define hardware-facing status and configuration domains.
- `struct ath9k_tx_queue_info`, `struct ath9k_11n_rate_series`, and `struct ath_tx_info` describe queue settings and transmit descriptor inputs.

## Control Flow

As a header, this file does not implement control flow, but its macros encode how TX descriptor fields are assembled. `set11nTries()`, `set11nRate()`, `set11nPktDurRTSCTS()`, `set11nRateFlags()`, and `set11nChainSel()` pack per-rate retry, rate, duration, RTS/CTS, HT40, short-GI, STBC, and chain-selection fields into descriptor words. The descriptor bit definitions are consumed when TX setup code constructs descriptors and when `mac.c` parses RX/TX status words.

## Dependencies

The header includes `<net/cfg80211.h>` for rate bandwidth types and depends on common ath9k bitfield macros such as `SM()` and hardware register naming conventions from surrounding headers. It forward-declares `struct ath_hw`, `struct ath9k_channel`, and `enum ath9k_int` for function prototypes.

## Integration Points

- `mac.c` uses descriptor and register bit definitions for queue, RX, TX, and interrupt programming.
- TX descriptor setup code outside this listed subset consumes `struct ath_tx_info`, rate series macros, queue flags, and status fields.
- RX handling in `recv.c` consumes `struct ath_rx_status` and RX error/filter flags.
- Main driver paths use queue enum values and MAC API prototypes for reset, start, stop, and station power-save filtering.

## Risks

- Descriptor structures are packed and 4-byte aligned; layout drift would break hardware DMA interpretation.
- Bit masks and shift constants must match hardware manuals for multiple chip generations.
- TX/RX status flags form contracts with mac80211 conversion code; changing semantics can cause false drops, wrong rates, or bad encryption status.
- Queue number constants such as `ATH9K_NUM_TX_QUEUES` and special queue mappings must remain consistent with `mac.c` and TX queue allocation.

## Test and Build Signals

Build signals are broad because almost every ath9k MAC, TX, and RX file includes this header. Runtime signals include valid descriptor DMA, correct RX/TX status interpretation, successful aggregation, correct queue setup, and absence of descriptor corruption or invalid rate warnings.
