# Research: sources/linux/drivers/net/wireless/ath/ath12k/dp_tx.h

## Purpose
`dp_tx.h` declares common TX datapath helpers used by ath12k transmit paths and related RX/security setup code. It defines the small TX status payload used for HTT/WBM completion and exposes skb, descriptor, and encapsulation utilities.

## Important APIs/data structures
`struct ath12k_dp_htt_wbm_tx_status` carries completion acknowledgement state and ACK RSSI. Declarations cover bank profile release, encap type selection, native-wifi encapsulation conversion, TID extraction, metadata alignment, payload alignment, TX descriptor assignment/release, and TX buffer free.

## Control flow
This header defines call boundaries rather than implementing flow. A typical TX path chooses encap type, adjusts skb headers or metadata, assigns a descriptor from the pool, DMA-maps and submits the frame elsewhere, then later calls the free/release helpers on completion.

## Dependencies
It includes `core.h` and uses ath12k datapath types, HAL TCL encap types, skb types, TX ring structures, and TX descriptor parameter structures.

## Integration points
`dp_tx.c` implements the API. MAC/key paths use the corresponding encryption mapping declared elsewhere, and RX/HTT code shares TX datapath setup helpers through common headers. Descriptor management integrates with pdev TX pending accounting.

## Risks
The header exposes pointer ownership-sensitive helpers, especially `ath12k_dp_tx_align_payload()` which may replace the skb. Missing declaration of `ath12k_dp_tx_get_encrypt_type()` here means users include another header for that helper, so API discoverability is split.

## Test/build signals
Compilation verifies structure visibility for TX callers. Runtime signals include stable TX completions, correct skb ownership after alignment, no descriptor pool depletion, and expected WBM completion status interpretation.
