# Research: sources/linux/drivers/ntb/ntb_transport.c

## Purpose
This file implements the generic NTB software queue-pair transport layer. It creates an `ntb_transport` bus for higher-level client drivers, partitions NTB memory windows into per-queue rings, negotiates link and memory-window size through scratchpads, and moves packets over NTB memory windows using CPU copies or DMA.

## Important APIs/data structures
Key structures are `struct ntb_transport_ctx` for per-NTB transport state, `struct ntb_transport_qp` for a queue pair, `struct ntb_transport_mw` for mapped memory-window buffers, and `struct ntb_queue_entry` for queued TX/RX buffers. Ring payloads carry `struct ntb_payload_header` with version, length, and flags. Exported APIs include client-device and client-driver registration, queue creation/freeing, RX/TX enqueue, link up/down/query, queue number lookup, max-size lookup, and TX free-entry count.

Module parameters include `max_mw_size`, `transport_mtu`, `max_num_clients`, `copy_bytes`, `use_dma`, optional `use_msi`, and `tx_memcpy_offload`.

## Control flow
Module init registers the `ntb_transport` bus and an NTB client. On NTB probe, the driver validates inbound MW support, optionally initializes NTB MSI, determines MW and QP counts from peer windows, scratchpads, and doorbells, maps peer MWs with write-combining, initializes QP state, registers the NTB context callbacks, enables the link, and triggers link negotiation.

Link work writes local version, QP count, MW count, and MW sizes to peer scratchpads, reads the peer values back, configures inbound MW translations, initializes QP ring regions, exchanges MSI descriptors when enabled, and schedules QP link work for client-ready queues. TX enqueue pulls an entry from the free list, writes payload data into the peer MW using DMA or CPU copy, publishes the header done flag, then rings an MSI or doorbell. RX processing is tasklet-driven by doorbell/MSI events, validates headers and packet sequence, copies into posted buffers, advances ring indices, and calls client callbacks.

## Dependencies
The file depends on NTB core APIs, PCI resources, DMAEngine, DMA mapping, tasklets, workqueues, debugfs, kernel device/bus infrastructure, scratchpads, doorbells, and optionally `CONFIG_NTB_MSI`.

## Integration points
Transport clients register through `ntb_transport_register_client()` and allocate queues with `ntb_transport_create_queue()`. The NTB hardware driver supplies memory windows, scratchpads, and doorbells through `struct ntb_dev_ops`. The MSI helper is used when `use_msi` is enabled and extra memory windows are available.

## Risks
Only two-port devices are supported despite warnings for multi-port hardware. The protocol relies on matching scratchpad version, MW count, QP count, and ring sizing on both hosts. DMA paths have alignment and mapping fallbacks, but misuse of DMA directions or stale cookies can affect correctness. Queue teardown must synchronize tasklets, delayed work, DMA, and optional TX copy threads. The scratchpad negotiation reuses persistent registers and explicitly clears them on cleanup.

## Test/build signals
The module logs `Software Queue-Pair Transport over NTB` with version 4 at init. Debugfs exposes per-QP stats when available. Functional signals include successful client-device registration, QP link-up callbacks, increasing TX/RX packet counters, and transport clients successfully exchanging data with either doorbell or MSI notifications.
