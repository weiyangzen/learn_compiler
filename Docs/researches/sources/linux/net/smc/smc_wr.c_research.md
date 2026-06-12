# Research: sources/linux/net/smc/smc_wr.c

## Purpose

`smc_wr.c` implements the SMC-R work-request layer over InfiniBand/RDMA verbs. It allocates and initializes WR buffers, posts send and receive WRs, tracks pending sends, handles CQ completions in tasklets, demultiplexes received control messages, registers memory regions, and tears down DMA mappings safely.

## Important APIs and Data Structures

- `struct smc_wr_tx_pend` tracks one pending send WR, including WR ID, completion handler, status, link, slot index, private handler storage, and optional completion wait.
- `smc_wr_tx_get_free_slot()`, `smc_wr_tx_send()`, `smc_wr_tx_send_wait()`, `smc_wr_tx_put_slot()`, `smc_wr_tx_get_v2_slot()`, and `smc_wr_tx_v2_send()` manage send slots.
- `smc_wr_rx_register_handler()` registers message-type handlers in `smc_wr_rx_hash`.
- `smc_wr_rx_post_init()`, `smc_wr_rx_cq_handler()`, and `smc_wr_tx_cq_handler()` drive receive and send completion processing.
- `smc_wr_alloc_link_mem()`, `smc_wr_create_link()`, `smc_wr_free_link()`, and related free functions own WR memory and DMA mapping lifecycle.

## Control Flow

Senders reserve a slot by setting a bit in `wr_tx_mask`, fill the WR buffer and pending metadata, then post through `ib_post_send()`. Completion queue callbacks schedule per-device tasklets. TX tasklets poll CQEs, map `wr_id` back to a pending slot or the SMC-Rv2 large slot, clear metadata and buffers, complete waiters, call the registered handler, wake slot waiters, and schedule link-down handling on failed completions.

Receive setup posts all receive WRs. RX tasklets poll receive completions, update completion IDs and timestamps, demultiplex successful messages through handlers keyed by the WR header type, and repost receive WRs. Selected receive errors trigger link-down and wake drain waiters.

Link creation maps RX, TX, and optional v2 shared buffers for DMA, initializes SGEs and WR templates, sets wait queues and percpu references, and records QP capabilities. Freeing drains CQs, wakes waiters, waits for references to die, and unmaps DMA.

## Dependencies

The file depends on RDMA/IB verbs, SMC link and link-group state, tasklets, wait queues, completions, bitmaps, percpu references, DMA mapping APIs, hash tables, and link-down scheduling from SMC core.

## Integration Points

CDC and LLC message layers allocate WR slots and register RX handlers through this file. TX data path uses RDMA write WR templates prepared here. SMC IB device add/remove initializes or kills CQ tasklets. Link setup/teardown calls allocation, creation, drain, and free APIs.

## Risks

This file is concurrency-sensitive. WR slot bits, pending metadata, completions, CQ polling, and link references must stay synchronized across process context and tasklets. DMA mappings must match buffer lengths and direction, especially for SMC-Rv2 shared buffers. `smc_wr_rx_hash` is intentionally lockless after registration; registering handlers after WRs are active would be unsafe. Failure paths must wake waiters to avoid teardown hangs.

## Test and Build Signals

Build signals include SMC-R with RDMA verbs and SMC-Rv2 enabled. Runtime validation should cover WR slot exhaustion, send completion handlers, synchronous send waits, receive demultiplexing for CDC/LLC messages, MR registration success/failure, CQ drain on link teardown, DMA mapping failures, and link-down behavior on retry/RNR/flush errors.
