# Research: sources/linux/drivers/net/ethernet/stmicro/stmmac/descs_com.h

## Purpose
This header provides inline helpers for setting descriptor fields that differ between normal and enhanced descriptors and between ring and chained DMA modes.

## Important APIs/Data Structures
Ring-mode helpers are `ehn_desc_rx_set_on_ring`, `enh_desc_end_tx_desc_on_ring`, `enh_set_tx_desc_len_on_ring`, `ndesc_rx_set_on_ring`, `ndesc_end_tx_desc_on_ring`, and `norm_set_tx_desc_len_on_ring`. Chain-mode helpers are `ehn_desc_rx_set_on_chain`, `enh_desc_end_tx_desc_on_chain`, `enh_set_tx_desc_len_on_chain`, `ndesc_rx_set_on_chain`, `ndesc_tx_set_on_chain`, and `norm_set_tx_desc_len_on_chain`. They operate on `struct dma_desc`.

## Control Flow
Each helper performs a small descriptor update: setting end-of-ring flags, second-address-chained bits, and buffer length fields. Ring-mode TX length helpers split large buffers across buffer1 and buffer2 fields; chain-mode length helpers only program buffer1 length because descriptor chaining handles continuation.

## Dependencies
The helpers depend on descriptor bit definitions from `descs.h`, buffer-size constants from common STMMAC headers, endian conversion, and field-preparation macros.

## Integration Points
Normal/enhanced descriptor operation tables call these helpers while initializing RX descriptors, preparing TX descriptors, and marking ring ends in ring or chained mode.

## Risks
`ehn_desc_rx_set_on_ring` appears misspelled but is the actual symbol name callers must use. Length helpers OR new fields into descriptors, so callers must clear descriptors before reuse or avoid stale size bits. Buffer-size limits differ between normal and enhanced descriptors; using the wrong helper can overrun mask widths.

## Test/Build Signals
Build all descriptor modes through the STMMAC core. Runtime validation should include normal/enhanced descriptors in both ring and chain modes, buffer lengths just below and above split thresholds, and final descriptor wrap handling.
