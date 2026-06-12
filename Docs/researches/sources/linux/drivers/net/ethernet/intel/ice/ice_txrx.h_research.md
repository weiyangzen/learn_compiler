# Research: sources/linux/drivers/net/ethernet/intel/ice/ice_txrx.h

## Purpose
`ice_txrx.h` defines the core Tx/Rx ring model, descriptor limits, offload flags, statistics helpers, interrupt moderation containers, and public datapath function prototypes used throughout the ice driver.

## Important APIs/data structures
Important constants include ring buffer sizes, `ICE_MAX_BUF_TXD`, `ICE_MAX_DATA_PER_TXD`, `DESC_NEEDED`, `ICE_DESC_UNUSED()`, Tx offload flags, XDP result bits, ITR defaults, and WB_ON_ITR register composition. `enum ice_tx_buf_type` classifies completion cleanup behavior. `struct ice_tx_buf` stores per-descriptor SKB/XDP/dummy buffer state and DMA mapping. `struct ice_tx_offload_params` carries context/data descriptor fields. `struct ice_ring_stats` and `ice_stats_read()`/`ice_stats_inc()` provide u64-safe counters. `struct ice_rx_ring`, `struct ice_tx_ring`, `struct ice_tstamp_ring`, and `struct ice_ring_container` are the main queue data structures.

## Control flow
The header supplies inline predicates and iterator macros used by implementation files. `ice_ring_ch_enabled()` checks channel attachment, `ice_ring_is_xdp()` checks XDP ring state, `ice_for_each_rx_ring()` and `ice_for_each_tx_ring()` walk q_vector containers, and `ice_rx_pg_order()` currently fixes Rx page order at zero. Prototypes expose allocation, cleanup, NAPI, Tx start, queue select, Flow Director, control queue, and timestamp-ring lifecycle functions.

## Dependencies
It depends on `ice_type.h`, hardware descriptor definitions, libeth types, Linux netdev/SKB/XDP/page-pool types, and many forward declarations supplied by broader ice headers.

## Integration points
This header is included by datapath, setup/teardown, interrupt, XDP, XSK, timestamp, and statistics code. The structure layout groups read-mostly, read-write, and cold fields to support cache-friendly datapath access.

## Risks
Changing ring layout or flags can have broad performance and correctness impact. `ICE_DESC_UNUSED()` assumes one empty descriptor and correct producer/consumer indexes. Tx buffer type must match completion cleanup ownership. ITR constants encode hardware granularity. The fixed cache-line assumption is documented and tied to probe-time validation elsewhere.

## Test/build signals
Build signals include type completeness for all users and no structure member mismatches. Runtime signals include correct queue allocation/free, no descriptor leaks, stable per-ring stats reads on 32-bit and 64-bit systems, correct XDP/SKB cleanup by buffer type, and expected interrupt moderation behavior.
