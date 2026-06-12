# Research: sources/linux/drivers/net/ethernet/qlogic/qed/qed_ll2.c

## Purpose

This file implements QED LL2, the driver's low-level L2 queue facility used by non-regular Ethernet personalities and passthrough packet paths. It owns LL2 connection allocation, queue start/stop ramrods, Rx/Tx descriptor management, completion handling, OOO loopback support, statistics collection, and the public `qed_ll2_ops_pass` callbacks consumed by higher protocol drivers.

## Important APIs/Data Structures

- `qed_ll2_ops_pass` exposes the skb-facing LL2 interface: `start`, `stop`, `start_xmit`, `register_cb_ops`, and `get_stats`.
- Core connection lifecycle APIs are `qed_ll2_acquire_connection()`, `qed_ll2_establish_connection()`, `qed_ll2_terminate_connection()`, `qed_ll2_release_connection()`, `qed_ll2_alloc()`, `qed_ll2_setup()`, and `qed_ll2_free()`.
- Packet submission APIs are `qed_ll2_post_rx_buffer()`, `qed_ll2_prepare_tx_packet()`, and `qed_ll2_set_fragment_of_tx_packet()`.
- `struct qed_cb_ll2_info` and `struct qed_ll2_buffer` are the higher-level callback/buffer bookkeeping used by `qed_ll2_start()` and `qed_ll2_start_xmit()`.
- The implementation relies on the LL2 structures declared in `qed_ll2.h`: `struct qed_ll2_info`, `struct qed_ll2_rx_queue`, `struct qed_ll2_tx_queue`, `struct qed_ll2_rx_packet`, and `struct qed_ll2_tx_packet`.
- Queue sizing constants are `QED_LL2_TX_SIZE` and `QED_LL2_RX_SIZE`; invalid Tx stats are represented by `QED_LL2_INVALID_STATS_ID`.

## Control Flow

- `qed_ll2_alloc()` allocates the per-hwfn array of LL2 connections and assigns each `my_id`; `qed_ll2_setup()` initializes per-connection mutexes.
- `qed_ll2_acquire_connection()` selects a free handle from the legacy or context-based handle range, validates callbacks, copies input parameters, caps `tx_max_bds_per_packet`, allocates Rx/Tx chains, allocates OOO buffers when needed, and registers interrupt callbacks.
- `qed_ll2_establish_connection()` resets chains and descriptor lists, acquires a CID, computes queue and stats IDs, programs Rx producer addresses or context-based doorbell data, starts Rx and Tx queues through slowpath ramrods, enables light L2 parsing for relevant personalities, submits OOO buffers, and adds FCoE/FIP protocol filters for FCoE LL2 connections.
- Rx posting uses `qed_ll2_post_rx_buffer()`: it consumes a free packet descriptor and chain entries, fills a `core_rx_bd_with_buff_len`, optionally queues it in `posting_descq`, and eventually notifies firmware via `qed_ll2_post_rx_buffer_notify_fw()`.
- Tx posting uses `qed_ll2_prepare_tx_packet()` for the first BD, optional `qed_ll2_set_fragment_of_tx_packet()` calls for remaining BDs, and `qed_ll2_tx_packet_notify()` to move ready descriptors to `active_descq` and ring the Tx doorbell.
- Completion flow is interrupt-callback driven. Regular Rx completions parse CQEs, move descriptors back to free lists, and invoke `rx_comp_cb`; Tx completions compare firmware and software consumers, consume BDs, and invoke `tx_comp_cb`.
- OOO LL2 connections use specialized completion handlers, `qed_ll2_lb_rxq_completion()` and `qed_ll2_lb_txq_completion()`, to move `qed_ooo_buffer` objects between free, ready, isle, Rx, and Tx states.
- Stop/release flow is split: `qed_ll2_terminate_connection()` stops firmware queues, unregisters callbacks, removes doorbell recovery entries and protocol filters, and flushes active packets; `qed_ll2_release_connection()` frees chains, descriptors, CIDs, and OOO backing buffers, then marks the connection inactive.
- The public `qed_ll2_start()` path allocates DMA-mapped Rx buffers, starts LL2 on the affinity hwfn and sometimes the leading hwfn for storage CMT, optionally starts the OOO queue for iSCSI/NVMeTCP, installs LLH MAC filtering, and records the LL2 MAC address.

## Dependencies

- Linux kernel facilities include DMA mapping, SKB helpers, VLAN helpers, linked lists, spinlocks, mutexes, workqueue/kernel memory allocation, IO register writes, and byte-order helpers.
- Firmware and hardware queue contracts are expressed through `qed_hsi.h`, `qed_iro_hsi.h`, `qed_sp.h`, `qed_hw.h`, and register macros such as `DIRECT_REG_WR`, `DIRECT_REG_WR64`, `GET_GTT_REG_ADDR`, and `DB_ADDR_SHIFT`.
- Interrupt integration uses `qed_int_register_cb()`, `qed_int_unregister_cb()`, and status block indices/consumers returned through the interrupt layer.
- Context and CID management use `qed_cxt_acquire_cid()`, `qed_cxt_get_cid_info()`, and `qed_cxt_release_cid()`.
- Doorbell recovery hooks are registered and removed through `qed_db_recovery_add()` and `qed_db_recovery_del()`.
- Storage and OOO behavior depends on `qed_ooo_*` helpers and personality checks for FCoE, iSCSI, NVMeTCP, RoCE, and iWARP.

## Integration Points

- `qed_main.c` allocates/deallocates the LL2 interface during slowpath start/stop when a personality uses LL2, and higher protocol drivers access this implementation through `qed_ll2_ops_pass`.
- Protocol clients provide `struct qed_ll2_cb_ops` through `qed_ll2_register_cb_ops()`, then receive SKBs on Rx and Tx completion notifications through the registered callbacks.
- Firmware integration happens through core Rx/Tx queue start and stop ramrods posted on the SPQ and through doorbells for producer updates.
- LLH filtering is updated for LL2 MAC addresses and FCoE/FIP ethertypes so relevant packets reach the LL2 queue.
- Statistics are read from Tstorm, Ustorm, Pstorm, and port statistic memory windows through `qed_ll2_get_stats()` and aggregated for CMT storage configurations.

## Risks

- Descriptor list and chain state must remain synchronized; mismatches between active descriptors and consumed chain elements can drop packets or corrupt completion accounting.
- `qed_ll2_set_fragment_of_tx_packet()` checks `cur_send_packet` before taking the Tx lock, so callers must preserve the expected serialized Tx packet construction contract.
- Partial Tx setup failures can leave ownership of DMA mappings to eventual completion, as noted in `qed_ll2_start_xmit()`.
- Rx buffer replacement failure intentionally reuses buffers, but repeated allocation or DMA mapping failures reduce packet delivery and can lead to buffer deallocation on repost failure.
- OOO handling has several state transitions and event-specific paths; unexpected CQE or TCP event types return errors and can stop replenishment.
- Several stop paths depend on disabling callback registration before queue flush and unregister; ordering mistakes could race completions against resource release.
- `qed_ll2_stop()` removes the LL2 MAC filter twice for non-NVMeTCP paths in the visible code, which is a notable behavior to preserve or audit if this area changes.

## Test/Build Signals

- Build signal: this file requires the LL2 HSI structures, chain helpers, interrupt APIs, OOO APIs, and protocol personality macros to compile together with `qed_ll2.h`.
- Lifecycle signal: successful `qed_ll2_start()` should allocate all Rx buffers, acquire and establish LL2 connections, install LLH filters when applicable, and set `cdev->ll2->handle` away from `QED_LL2_UNUSED_HANDLE`.
- Runtime signal: Rx and Tx completions should drain firmware consumer deltas, return descriptors to free lists, and invoke registered callbacks without `DP_NOTICE` messages about empty queues or BD mismatches.
- Statistics signal: `qed_ll2_stats()` should read and accumulate queue stats and, for storage CMT engine 1, merge stats from the leading hwfn.
- Failure-path signal: allocation, SPQ ramrod, DMA mapping, and PTT acquisition failures should unwind by terminating/releasing connections and killing LL2 buffers without leaking active descriptors.
