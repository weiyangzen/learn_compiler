# Research: sources/linux/drivers/net/ethernet/broadcom/bnge/bnge_txrx.c

## Purpose

`bnge_txrx.c` implements the fast-path packet movement for the Broadcom `bnge` Ethernet driver. It handles MSI-X interrupt scheduling, NAPI notification queue polling, completion queue processing, receive buffer recycling, normal RX packet construction, TPA/GRO receive aggregation, TX descriptor submission, TX completion cleanup, HWRM completion/event dispatch, and `ndo_features_check` filtering.

The file is the central runtime bridge between hardware completion records and Linux networking objects. On RX it converts RX, RX aggregate, and TPA completion records into `sk_buff`s and replenishes RX rings. On TX it converts outgoing `sk_buff`s into hardware TX BDs, kicks the TX doorbell, and later frees DMA mappings and SKBs when completions arrive.

## Important APIs and Data Structures

- `bnge_msix()` is the MSI-X interrupt handler. It prefetches the next notification queue entry and schedules the owning NAPI instance.
- `bnge_napi_poll()` is the public NAPI poll entry. It consumes notification queue entries, marks completion queues with pending work, polls CQ work, arms CQs/NQ when complete, and returns RX work done.
- `bnge_start_xmit()` is the transmit entry point used by the netdev TX path. It maps SKB head/frags, builds one long TX BD plus an extension BD and optional fragment BDs, updates `tx_prod`, and rings the TX doorbell.
- `bnge_features_check()` removes unsupported VLAN, SG, checksum, and GSO features for packets that cannot be represented by this TX descriptor format.
- `bnge_reuse_rx_data()` is exported to the companion header and requeues an RX head buffer at the producer index without allocating a replacement.
- `struct bnge_napi`, `struct bnge_nq_ring_info`, and `struct bnge_cp_ring_info` form the interrupt/NAPI/completion hierarchy used throughout polling.
- `struct bnge_rx_ring_info` owns RX head descriptors, RX aggregate descriptors, page-pool backed buffers, TPA state, producer/consumer tracking, and RX doorbells.
- `struct bnge_tx_ring_info` owns TX descriptors, software TX buffer metadata, producer/consumer state, TX queue identity, doorbell state, and fault state.
- Hardware completion and descriptor structures from `linux/bnge/hsi.h` drive parsing: `struct tx_cmp`, `struct rx_cmp`, `struct rx_cmp_ext`, `struct rx_agg_cmp`, `struct rx_tpa_start_cmp`, `struct rx_tpa_start_cmp_ext`, `struct rx_tpa_end_cmp`, `struct rx_tpa_end_cmp_ext`, `struct nqe_cn`, and HWRM completion structures.
- Event bits accumulated in `bnapi->events` include `BNGE_RX_EVENT`, `BNGE_AGG_EVENT`, and `BNGE_TX_CMP_EVENT`; they defer RX/TX doorbell and cleanup work until the end of a poll batch.

## Control Flow

Interrupt and polling flow:

1. `bnge_msix()` receives the MSI-X interrupt, derives the owning `bnge_napi`, prefetches the current notification queue descriptor, and calls `napi_schedule()`.
2. `bnge_napi_poll()` first drains any `nqr->has_more_work` CQs from a prior budget-limited pass, then walks valid NQ completions.
3. For CQ notifications, `bnge_napi_poll()` marks the target `bnge_cp_ring_info` as notified, records the hardware toggle, and calls `__bnge_poll_work()` with remaining budget.
4. `__bnge_poll_work()` walks completion queue entries until an invalid entry, partial completion, TX wake threshold shortcut, or RX budget exhaustion.
5. `__bnge_poll_cqs_done()` writes CQ doorbells with either `DBR_TYPE_CQ_ARMALL` or `DBR_TYPE_CQ`, and then calls `__bnge_poll_work_done()` to process deferred TX cleanup and RX/aggregate producer doorbells.
6. If all work is done, `bnge_napi_poll()` completes NAPI and arms the notification queue doorbell.

RX flow:

1. `__bnge_poll_work()` identifies RX completion types and calls `bnge_rx_pkt()` when budget is available. In netpoll/no-budget mode it calls `bnge_force_rx_discard()` to recycle/discard RX packets on combined rings.
2. `bnge_rx_pkt()` validates the second RX completion entry, checks descriptor ordering with `rx_next_cons`, handles TPA aggregate/start/end completions, verifies aggregate completions with `bnge_agg_bufs_valid()`, and records RX/aggregate events for later doorbell writes.
3. For normal packets, it either copies small packets with `bnge_copy_skb()` and immediately reuses the original head buffer, or replaces the head buffer with `bnge_rx_skb()`.
4. Aggregate fragments are attached with `bnge_rx_agg_netmems_skb()`, which delegates to `__bnge_rx_agg_netmems()` to add page-pool `netmem_ref` frags, allocate replacements, sync DMA for CPU, and recycle on allocation failure.
5. RSS hash, VLAN tag, protocol, checksum state, RX queue, and GRO delivery are set before `bnge_deliver_skb()` passes the packet to `napi_gro_receive()`.
6. Error paths call `bnge_reuse_rx_data()` and/or `bnge_reuse_rx_agg_bufs()` to keep rings populated, schedule RX reset on impossible ordering, and return `-EBUSY`, `-ENOMEM`, or `-EIO` to the poll loop.

TPA/GRO flow:

1. `bnge_tpa_start()` allocates a software TPA aggregate index, validates the starting RX consumer, swaps the consumed head buffer into `struct bnge_tpa_info`, posts replacement descriptors, records packet length, hash/GSO metadata, VLAN metadata, and header offsets.
2. `bnge_tpa_agg()` stores each aggregate completion into the TPA info array and rejects more than `MAX_SKB_FRAGS`.
3. `bnge_tpa_end()` validates aggregate count and errors, builds or copies the head SKB, attaches aggregate frags, applies protocol/hash/VLAN/checksum metadata, optionally completes GRO metadata through `bnge_gro_skb()`, and returns the completed SKB.
4. `bnge_abort_tpa()` and `bnge_reuse_rx_agg_bufs()` recycle aggregate pages when the TPA packet is aborted.

TX flow:

1. `bnge_start_xmit()` selects the TX queue and hardware TX ring from `skb_get_queue_mapping()` and `bn->tx_ring_map`.
2. It checks descriptor availability with `bnge_tx_avail()` and may stop the netdev queue through `netif_txq_try_stop()`.
3. It prepares VLAN metadata, CFA action metadata, no-FCS flags, and pads short Ethernet frames via `eth_skb_pad()`.
4. It maps the SKB linear data into the first long TX BD, writes an opaque value that encodes ring, index, and BD count, and writes the extension BD with LSO/checksum/VLAN/CFA fields.
5. It maps each SKB fragment into a TX BD, marks the final BD with `TX_BD_FLAGS_PACKET_END`, accounts bytes via `netdev_tx_sent_queue()`, advances `tx_prod`, and either rings the doorbell immediately or defers the kick while setting `NO_CMPL` where safe.
6. DMA mapping failures unwind all already-mapped buffers, free the SKB, kick a pending doorbell if required, clear the software SKB slot, and increment TX drop stats.

TX completion flow:

1. TX completions parsed by `__bnge_poll_work()` update `txr->tx_hw_cons` from either the opaque field or coalesced SQ consumer index, then set `BNGE_TX_CMP_EVENT`.
2. `__bnge_poll_work_done()` calls `bnge_tx_int()` when TX completions are pending and no TX fault is set.
3. `__bnge_tx_int()` walks software TX entries from `tx_cons` to `tx_hw_cons`, unmaps the head and fragment DMA mappings, consumes SKBs with `napi_consume_skb()`, updates `tx_cons`, and wakes stopped TX queues via `__netif_txq_completed_wake()`.

HWRM and async event flow:

- `bnge_hwrm_handler()` handles HWRM done and async event completion types present in completion queues or notification queues.
- HWRM done completions call `bnge_hwrm_update_token()`, which locates a matching wait token under RCU and marks it complete.
- Async link-related events go through `bnge_async_event_process()`, which calls `bnge_link_async_event_process()` and queues service processor work through `__bnge_queue_sp_work()`.

## Dependencies

- Linux networking APIs: NAPI, GRO, SKB allocation/building, checksum metadata, VLAN acceleration, netdev TX queue accounting, queue stop/wake helpers, RSS hash annotation, metadata destinations, and netpoll discard handling.
- Linux DMA/page-pool APIs: `dma_map_single()`, `skb_frag_dma_map()`, DMA sync/unmap helpers, `napi_build_skb()`, `page_pool_free_va()`, `skb_add_rx_frag_netmem()`, and page-pool recycle marking.
- Hardware interface definitions from `linux/bnge/hsi.h` provide all descriptor layouts, completion layouts, bit masks, shifts, and completion type values.
- Local headers provide driver-private state and helpers: `bnge.h` for doorbell writes and service events, `bnge_netdev.h` for ring structures and allocator prototypes, `bnge_hwrm.h`/`bnge_hwrm_lib.h` for HWRM token/event handling, `bnge_rmem.h` for page/ring sizing, and `bnge_txrx.h` for ring helper macros and exported declarations.
- The C file calls external local helpers visible through included headers, including `bnge_alloc_rx_data()`, `__bnge_alloc_rx_frag()`, `bnge_alloc_rx_netmem()`, `bnge_find_next_agg_idx()`, `bnge_link_async_event_process()`, and `__bnge_queue_sp_work()`.

## Integration Points

- Netdev operations connect to `bnge_start_xmit()` and `bnge_features_check()`.
- NAPI setup connects the kernel polling mechanism to `bnge_napi_poll()`.
- MSI-X interrupt setup connects hardware interrupt vectors to `bnge_msix()`.
- RX ring allocation/refill code must initialize `rx_prod`, `rx_next_cons`, `rx_buf_ring`, `rx_agg_buf_ring`, `rx_agg_bmap`, TPA arrays, page pools, and doorbell records in the shapes assumed here.
- TX ring setup must initialize descriptor rings, software TX metadata, `tx_prod`, `tx_cons`, `tx_hw_cons`, `tx_napi_idx`, `txq_index`, and `tx_db`.
- Completion queue and notification queue setup must encode notification handles compatible with `BNGE_NQ_HDL_IDX()` and `BNGE_NQ_HDL_TYPE()`.
- HWRM command submission must create wait tokens on `bd->hwrm_pending_list` with sequence IDs that `bnge_hwrm_update_token()` can complete.
- Firmware/hardware descriptor format must match the validity-bit tests and completion type ranges used by `TX_CMP_VALID()`, `RX_CMP_VALID()`, `RX_AGG_CMP_VALID()`, and `NQ_CMP_VALID()`.

## Risks

- RX and TX reset paths are currently placeholders: `bnge_sched_reset_rxr()` and `bnge_sched_reset_txr()` mark state and contain `TODO: Initiate reset task`. Faults can be detected but full recovery depends on missing integration.
- Ring consumer/producer arithmetic is mask-heavy. Incorrect ring sizes, masks, or opaque encoding would cause descriptor reuse corruption or invalid completion handling.
- RX aggregate buffer reuse allows producer and consumer indexes to be equal; the code handles this by clearing consumed entries before reuse, but this is fragile and depends on bitmap correctness.
- TPA aggregate ID mapping depends on `agg_id_tbl` and `agg_idx_bmap` staying synchronized. Missing cleanup after abnormal paths could leak aggregate slots or associate completions with the wrong TPA state.
- `bnge_tpa_agg()` does not explicitly validate the lookup result before indexing `rx_tpa`; it assumes starts/end ordering and valid firmware IDs.
- `bnge_rx_pkt()` schedules RX reset on unexpected `rx_next_cons`; until reset exists, repeated invalid completions could leave the ring impaired.
- TX error unwind relies on the exact descriptor order used by `bnge_start_xmit()`. The fragment unmap loop starts from the saved producer and advances through already-mapped descriptors; changes to descriptor layout must update this path in lockstep.
- `bnge_start_xmit()` indexes `bnge_lhint_arr[length >> 9]` after feature checks are expected to have rejected overlarge offload cases. Non-offloaded packets with larger `length >> 9` still need confidence from MTU/ring constraints.
- Memory ordering is essential. Completion valid checks are followed by `dma_rmb()`, and TX doorbells are preceded by `wmb()`. Removing or weakening these barriers could expose stale descriptors or notify hardware before descriptors are visible.
- Netpoll discard mutates completion error bits before calling the normal RX path. That is intentional for recycling, but any future completion structures must remain compatible with this forced-error approach.

## Test/Build Signals

- Build coverage should at minimum compile the `bnge` driver with this file under configurations with and without `CONFIG_INET`, because GRO tunnel helpers are conditionally compiled.
- Static build signals include successful resolution of descriptor masks/shifts from `linux/bnge/hsi.h`, ring structures from `bnge_netdev.h`, and doorbell helpers from `bnge.h`.
- TX runtime signals include successful DMA mapping/unmapping under `bnge_start_xmit()` and `__bnge_tx_int()`, no persistent `NETDEV_TX_BUSY`, correct TX queue wake behavior, and TX drop increments only on real mapping/padding failures.
- RX runtime signals include no unexpected `RX cons != expected cons` warnings, no repeated `-EBUSY` partial completion loops, valid RX/aggregate doorbell advancement, and packet delivery through `napi_gro_receive()`.
- TPA/GRO signals include no aggregate count mismatches, no `MAX_SKB_FRAGS` warnings, correct VLAN/hash/checksum metadata on coalesced packets, and stable operation with `BNGE_NET_EN_GRO` enabled and disabled.
- Fault-path signals include warnings for invalid TX completions or TPA/RX ordering errors. Because reset scheduling is incomplete in this file, tests that inject bad completions should verify the fault flags and warning behavior rather than expecting full recovery from this file alone.
