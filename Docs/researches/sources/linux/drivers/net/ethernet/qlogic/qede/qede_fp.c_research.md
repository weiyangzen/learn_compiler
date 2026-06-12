# Research: sources/linux/drivers/net/ethernet/qlogic/qede/qede_fp.c

## Purpose

`qede_fp.c` implements the QEDE Ethernet driver's data-plane fast path. It owns RX buffer provisioning, TX descriptor construction, completion handling, NAPI polling, MSI-X fast-path interrupt dispatch, XDP receive/transmit support, TPA/GRO aggregation handling, PTP timestamp handoff hooks, queue selection, and per-packet offload feature validation. The file is shared by the driver load path and netdev operations through functions exported to the rest of the QEDE driver.

## Important APIs and Data Structures

- RX API: `qede_alloc_rx_buffer()`, `qede_recycle_rx_bd_ring()`, `qede_update_rx_prod()`, `qede_has_rx_work()`, `qede_rx_process_cqe()`, and `qede_rx_int()` manage page-backed RX buffers, completion ring consumption, checksum metadata, RSS hash setup, VLAN tag handoff, jumbo packets, and NAPI delivery.
- TX API: `qede_start_xmit()`, `qede_free_tx_pkt()`, `qede_tx_int()`, `qede_txq_has_work()`, and `qede_update_tx_producer()` manage SKB DMA mapping, firmware BDs, doorbell writes, completion unmapping, queue stop/wake logic, and netdev byte/packet accounting.
- XDP API: `qede_xdp_transmit()`, `qede_xdp_xmit()`, `qede_xdp_tx_int()`, and `qede_rx_xdp()` support XDP TX, redirect, drop, abort, page handoff, and XDP frame return.
- NAPI and IRQ API: `qede_poll()` is the NAPI poll method; `qede_msix_fp_int()` disables the status block interrupt and schedules NAPI.
- Netdev helpers: `qede_select_queue()` maps SKBs to QEDE TX queue indexes; `qede_features_check()` disables unsupported tunnel offloads.
- Important structures are `struct qede_fastpath`, `struct qede_rx_queue`, `struct qede_tx_queue`, `struct sw_rx_data`, `struct sw_tx_xdp`, `struct qede_agg_info`, firmware descriptor types such as `struct eth_tx_1st_bd`, `struct eth_tx_2nd_bd`, `struct eth_tx_3rd_bd`, `struct eth_tx_bd`, `union eth_rx_cqe`, and firmware chain helpers in `struct qed_chain`.

## Control Flow

RX starts when firmware advances the RX completion producer in the status block. `qede_msix_fp_int()` masks the interrupt and schedules NAPI. `qede_poll()` first reclaims TX and XDP TX completions, then calls `qede_rx_int()` when RX work is present. `qede_rx_int()` reads hardware and software completion indexes with an ordering barrier, consumes CQEs up to the NAPI budget, recycles completion chain entries, replenishes missing RX buffers, and writes new RX producers through `internal_ram_wr()`.

`qede_rx_process_cqe()` dispatches slowpath CQEs to `edev->ops->eth_cqe_completion()`, sends TPA CQEs to `qede_rx_process_tpa_cqe()`, and handles regular CQEs by locating the current software RX buffer. If an XDP program is attached, `qede_rx_xdp()` may consume the buffer for `XDP_TX`, redirect it, recycle it, or allow it to continue to the stack. Non-XDP packets are checksum-validated, converted into SKBs with `qede_rx_build_skb()`, extended with `qede_rx_build_jumbo()` when multiple BDs are reported, annotated with protocol/RSS/checksum/RX queue/PTP timestamp metadata, and delivered through `napi_gro_receive()`.

TPA/GRO flow is split across `qede_tpa_start()`, `qede_tpa_cont()`, and `qede_tpa_end()`. The start CQE builds the base SKB, records VLAN and RSS metadata, and initializes aggregation state. Continuation and end CQEs append page frags. End validates BD and length expectations, finalizes protocol/checksum/GSO metadata, then delivers through `qede_gro_receive()`.

TX begins in `qede_start_xmit()`. The function selects the per-netdev TX queue, determines offload type with `qede_xmit_type()`, optionally linearizes packets that exceed descriptor limits, reserves firmware BDs, handles PTP TX timestamp intent, maps the SKB head and frags, fills checksum/LSO/tunnel/VLAN/IPv6-extension fields, updates descriptor counts and software producer state, and rings the doorbell unless `netdev_xmit_more()` allows batching. Low descriptor availability stops the netdev queue; a paired barrier and immediate recheck avoid leaving a queue stopped after completions race in.

Completion flow in `qede_tx_int()` compares the firmware consumer to the chain consumer, calls `qede_free_tx_pkt()` to unmap DMA and free SKBs, updates netdev completion accounting, then wakes stopped queues if enough descriptors are available. XDP TX completion uses `qede_xdp_tx_int()` to unmap either external XDP frames or RX pages forwarded through `XDP_TX`.

## Dependencies

- Linux networking core: `net_device`, `napi_struct`, SKBs, GRO, VLAN acceleration, checksum metadata, tunnel offload feature masks, XDP APIs, BPF tracing, and netdev queue accounting.
- Linux DMA and memory primitives: `alloc_pages()`, page reference management, `dma_map_page()`, `dma_map_single()`, `dma_unmap_*()`, barriers (`wmb`, `rmb`, `smp_mb`), and page-backed SKB building.
- QED common/firmware interface: chain helpers, firmware CQE/BD structures, status block updates, interrupt ACKs, doorbells, and slowpath CQE callbacks exposed through `edev->ops`.
- QEDE headers and adjacent modules: `qede.h` supplies queue/state macros and structures; `qede_ptp.h` supplies RX/TX timestamp helpers; other QEDE files install `qede_poll()`, `qede_start_xmit()`, `qede_xdp_transmit()`, `qede_select_queue()`, and `qede_features_check()` into netdev/load paths.

## Integration Points

- `qede_main.c` allocates and initializes fast-path queues, registers NAPI with `qede_poll()`, requests MSI-X vectors with `qede_msix_fp_int()`, starts firmware RX/TX queues, and wires `qede_start_xmit()`, `qede_select_queue()`, `qede_xdp_transmit()`, and `qede_features_check()` into `net_device_ops`.
- `qede_ptp.c` is reached from this file through `qede_ptp_tx_ts()` during TX and `qede_ptp_record_rx_ts()` during RX completion processing.
- QED firmware callbacks are used for slowpath RX CQEs and status block/doorbell mechanics.
- Linux XDP redirect infrastructure is invoked via `xdp_do_redirect()` and flushed from `qede_poll()` through `xdp_do_flush()`.

## Risks

- Descriptor accounting is sensitive: TX mapping failures, TSO split BDs, OAL-style firmware chains, XDP page ownership, and jumbo/TPA multi-BD RX all require exactly matched producer/consumer, DMA unmap, and page lifetime handling.
- Queue stop/wake races are explicitly guarded by memory barriers; changes around `qede_tx_int()` or `qede_start_xmit()` can create permanent TX stalls.
- RX buffer lazy allocation and page segment reuse rely on `filled_buffers`, `page_offset`, and page refcounts staying consistent under allocation failures.
- XDP paths change DMA direction and ownership. Incorrect handling can double-free pages, leak DMA mappings, or pass modified packet offsets incorrectly to the stack.
- Tunnel offload filtering in `qede_features_check()` is conservative for Geneve/IPIP; relaxing it risks firmware parsing unsupported encapsulations.
- TPA error paths use aggregation state and saved buffers; missing a recycle/unmap branch can wedge an RX ring.

## Test and Build Signals

- Build coverage comes from compiling the QEDE driver with the kernel networking, XDP/BPF, and QED dependencies enabled. Optional preprocessor paths depend on `CONFIG_INET`.
- Runtime smoke signals include successful interface open, MSI-X/NAPI activity, RX/TX traffic, checksum offload, TSO/TSO6, VLAN RX/TX, tunnel offloads, jumbo frames, GRO/TPA, and XDP pass/drop/tx/redirect paths.
- Failure signals include TX timeout, stopped queues that never wake, RX allocation errors, DMA mapping errors, `DP_ERR` messages about unexpected TPA/jumbo lengths, checksum error counters, XDP exception traces, and PTP timestamp skip counters when timestamping is requested.
- Regression tests should exercise allocation failure paths, queue drain/unload while traffic is active, XDP attach/detach, and encapsulated traffic that should lose offload features.
