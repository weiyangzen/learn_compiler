# Research: sources/linux/drivers/net/ethernet/meta/fbnic/fbnic_txrx.c

## Purpose

This file implements the FBNIC datapath. It handles TX descriptor construction and cleanup, checksum/LSO/timestamp offloads, RX page-pool buffer queues, RX completion parsing, XDP pass/drop/tx handling, NAPI polling, queue resource allocation, queue enable/disable, idle waits, flushing, interrupt moderation, and netdev queue memory management.

## Important APIs/Data Structures

- `fbnic_xmit_frame()` and `fbnic_features_check()` are installed as netdev TX and feature-check operations.
- `fbnic_alloc_napi_vectors()`, `fbnic_free_napi_vectors()`, `fbnic_alloc_resources()`, and `fbnic_free_resources()` own NAPI vector and ring resource lifetimes.
- `fbnic_enable()`, `fbnic_disable()`, `fbnic_fill()`, `fbnic_flush()`, `fbnic_napi_enable()`, and `fbnic_napi_disable()` control live queue state.
- `fbnic_msix_clean_rings()` schedules NAPI from MSI-X interrupts, and `fbnic_poll()` cleans TX and RX queues.
- `fbnic_queue_mgmt_ops` supports netdev queue memory stop/start replacement for RX queue memory.
- Internal structures and callbacks use `struct fbnic_ring`, `struct fbnic_q_triad`, `struct fbnic_napi_vector`, page pools, XDP buffers, and hardware TX/RX descriptor formats.

## Control Flow

TX starts in `fbnic_xmit_frame_ring()`: pad short frames, ensure descriptor space, initialize metadata, request timestamp/checksum/LSO offloads, map skb head and frags for DMA, write allocation descriptors, optionally request completion, and ring the doorbell. TX completions are read from TCQ by `fbnic_clean_tcq()`, which updates hardware heads, completes timestamps, unmaps DMA, frees SKBs/pages, updates BQL, and wakes stopped queues.

RX uses two buffer descriptor queues per queue triad: header pages and payload pages. Fill paths allocate page-pool netmem, prepare BD descriptors, and ring BDQ tails. RCQ cleanup processes header allocation, payload allocation, optional metadata, and final packet metadata descriptors. Complete packets become XDP buffers; XDP may pass to SKB/GRO, transmit through the XDP TX ring, drop, abort, or report length errors. Processed BDQs are drained and refilled.

Queue setup allocates NAPI vectors, maps TX/RX triads to hardware queue indices and MSI-X vectors, allocates DMA descriptor rings and per-ring context buffers, registers XDP RX queues, creates page pools, and binds netdev queues to NAPI. Enable paths program hardware base addresses, sizes, interrupt thresholds, drop/HDS settings, and queue controls.

## Dependencies

The file depends on Linux BPF/XDP, page pool, PCI IRQ, DMA mapping, iopoll, TCP, netdev queue, and NAPI APIs. Driver-local dependencies include CSR definitions, netdev-private state, PTP timestamp conversion state, firmware/IRQ helpers declared in `fbnic.h`, and ring/type constants from `fbnic_txrx.h`.

## Integration Points

- `fbnic_netdev.c` installs TX, features, queue management, allocation, and NAPI lifecycle calls.
- `fbnic_pci.c` calls enable/fill/disable/flush/idle/depletion helpers during up/down/service/PM paths.
- `fbnic_phylink.c` calls `fbnic_config_drop_mode()` when pause state changes.
- `fbnic_time.c` maintains timestamp high bits and offsets consumed by RX/TX timestamp conversion here.
- Stats aggregation functions feed netdev stats and queue stats after ring teardown.

## Risks

- Descriptor ring wrap and done-bit handling are performance-critical and correctness-critical; off-by-one errors can leak DMA mappings or corrupt completions.
- TX timestamp cleanup deliberately pauses SKB freeing until matching timestamp completion unless discarding; missing timestamp completions can stall cleanup.
- XDP TX reuses page-pool-backed pages and must synchronize DMA correctly for each segment.
- Page-pool reference bias and BDQ drain/fill ordering must remain balanced to avoid leaks or use-after-free.
- Queue replacement paths copy `struct fbnic_q_triad` state and restart one NAPI vector; partial failure must restore queues safely.

## Test/Build Signals

- Build should catch current netdev queue management, XDP, page-pool netmem, and NAPI APIs.
- Runtime tests should include normal TCP/UDP TX/RX, TSO/GSO, checksum offload, RX checksum modes, GRO, XDP_PASS, XDP_DROP, XDP_TX, XDP with frags, hardware timestamp TX/RX, interface up/down loops, queue resizing/replacement, and suspend/resume.
- Stress tests should watch for DMA mapping errors, page-pool leaks, stuck TX queues, idle wait timeouts, dropped completions, and interrupt moderation behavior under load.
