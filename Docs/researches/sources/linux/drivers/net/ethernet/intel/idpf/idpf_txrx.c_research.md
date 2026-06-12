# Research: sources/linux/drivers/net/ethernet/intel/idpf/idpf_txrx.c

## Purpose

`idpf_txrx.c` implements most vport queue lifecycle and split-queue data path logic for the Intel IDPF network driver. It allocates and releases TX, RX, buffer, completion, and interrupt-vector resources; maps queue groups onto NAPI vectors; handles split-queue transmit and receive cleaning; manages RX buffer refill rings; configures interrupt moderation; and initializes RSS LUT state. Single-queue TX/RX hot paths are selected or declared here but implemented elsewhere.

## Important APIs and Data Structures

- Queue allocation and release APIs exported from this file include `idpf_vport_queues_alloc()`, `idpf_vport_queues_rel()`, `idpf_rx_bufs_init_all()`, `idpf_vport_intr_alloc()`, `idpf_vport_intr_init()`, `idpf_vport_intr_ena()`, `idpf_vport_intr_deinit()`, and `idpf_vport_intr_rel()`.
- Runtime queue-pair control is exposed through `idpf_qp_switch()`, which builds a per-vector `idpf_queue_set`, initializes or cleans those queues, sends virtchnl enable/disable/configure messages, and toggles NAPI and netdev subqueues.
- TX APIs include `idpf_tx_start()`, `idpf_tx_timeout()`, `idpf_tx_buf_hw_update()`, `idpf_tx_res_count_required()`, `idpf_tso()`, `idpf_tx_drop_skb()`, `idpf_tx_splitq_build_ctb()`, `idpf_tx_splitq_build_flow_desc()`, and `idpf_wait_for_sw_marker_completion()`.
- RX APIs include `idpf_rx_process_skb_fields()` and split-queue internals such as `idpf_rx_splitq_clean()`, `idpf_rx_clean_refillq()`, and `idpf_rx_clean_refillq_all()`.
- Interrupt/RSS APIs include `idpf_vport_intr_update_itr_ena_irq()`, `idpf_vport_intr_write_itr()`, `idpf_config_rss()`, `idpf_fill_dflt_rss_lut()`, `idpf_init_rss_lut()`, and `idpf_deinit_rss_lut()`.
- The core data structures are the TX/RX queue types declared in `idpf_txrx.h`: `struct idpf_tx_queue`, `struct idpf_rx_queue`, `struct idpf_buf_queue`, `struct idpf_compl_queue`, `struct idpf_sw_queue`, `struct idpf_txq_group`, `struct idpf_rxq_group`, and `struct idpf_q_vector`.
- Split queues rely heavily on queue flags (`GEN_CHK`, `RFL_GEN_CHK`, `FLOW_SCH_EN`, `HSPLIT_EN`, `RSC_EN`, `XDP`, `XSK`, `SW_MARKER`) and generation-bit ring protocols.

## Control Flow

Queue setup starts with `idpf_vport_init_num_qs()`, `idpf_vport_calc_num_q_desc()`, `idpf_vport_calc_total_qs()`, and `idpf_vport_calc_num_q_groups()` deriving requested TX/RX/completion/buffer counts from virtchnl vport data, user configuration, queue model, CPU count, XDP state, and defaults. `idpf_vport_queues_alloc()` then allocates queue groups, initializes the fast-path `vport->txqs` array, gets XDP TX queues, allocates TX descriptors/completion descriptors, and allocates RX descriptors/buffer queue descriptors. Any error unwinds through `idpf_vport_queues_rel()`.

TX group allocation in `idpf_txq_group_alloc()` creates one or more `idpf_tx_queue` objects per group, assigns descriptor counts, packet-size limits, netdev/device pointers, optional CRC flags, flow-scheduling state, and refill queues. Split TX groups also get one completion queue. Descriptor allocation creates software buffer arrays, DMA descriptor rings, generation flags, XSK queue bindings, and flow-scheduler refill rings.

RX group allocation in `idpf_rxq_group_alloc()` creates either simple single-queue RX arrays or split RX queue sets with buffer queue sets and software refill queues. It derives header split and RSC flags from vport settings, assigns ptype lookup tables, descriptor counts, queue indexes, maximum packet size, low-watermark values, and refill queue links.

The TX hot path enters at `idpf_tx_start()`. It rejects invalid queue mappings, pads short frames to the hardware minimum, then dispatches to split or single queue transmit. `idpf_tx_splitq_frame()` computes descriptor and buffer needs, handles TSO setup, optional TX timestamp context descriptors, queue room checks, flow-scheduling buffer ID allocation, checksum command bits, BQL accounting, DMA mapping, descriptor construction, completion-pending accounting, and tail writes. Error paths call `idpf_tx_drop_skb()` or `idpf_tx_splitq_pkt_err_unmap()` to free mapped resources and restore queue/refill state.

Split TX completion runs through `idpf_tx_clean_complq()`. It reads completion descriptors while generation bits match, locates the TX queue by relative queue ID, distinguishes RE and RS completions, cleans descriptors or packet buffers, updates per-queue stats and BQL, advances the completion queue generation bit on wrap, and decides whether TX queues can be woken based on completion queue pressure and carrier/vport state.

Split RX polling runs through `idpf_vport_splitq_napi_poll()`, which services XSK sends, TX completion queues, and RX queues. `idpf_rx_splitq_clean()` consumes RX descriptors until budget or generation mismatch, validates descriptor ID, retrieves payload/header buffers by buffer queue ID and buffer ID, handles header split overflow workaround, builds libeth XDP buffers, reposts used buffer IDs to refill queues, runs XDP/pass-to-stack on EOP, saves partial frames, and updates RX statistics. After RX cleaning, buffer queues are refilled by `idpf_rx_clean_refillq_all()`, which allocates fresh DMA mappings and writes buffer queue tails in strides.

Interrupt setup starts with `idpf_vport_intr_alloc()` allocating q_vectors and per-vector queue pointer arrays. `idpf_vport_intr_init()` resolves vector IDs, maps queues to vectors, registers NAPI, asks device-specific register ops to fill interrupt register pointers, and requests IRQs. The IRQ handler only schedules NAPI. Poll completion re-enables interrupts through `idpf_vport_intr_update_itr_ena_irq()`, which samples net DIM and writes dynamic-control registers.

RSS setup is simple: `idpf_init_rss_lut()` allocates a LUT if needed and fills it round-robin over active RX queues; `idpf_config_rss()` sends RSS key and LUT virtchnl messages; `idpf_deinit_rss_lut()` frees the LUT.

## Dependencies

- Internal headers: `idpf.h`, `idpf_ptp.h`, `idpf_virtchnl.h`, `xdp.h`, and `xsk.h`.
- Types and macros from `idpf_txrx.h`, `idpf_lan_txrx.h`, and `virtchnl2_lan_desc.h` define descriptor layouts, queue structures, flags, queue model checks, and constants.
- Linux networking APIs include `net_device`, `sk_buff`, NAPI, MSI-X IRQ registration, netdev queue/BQL helpers, checksum/GSO helpers, GRO/RSC helpers, RSS queue defaults, page pools, DMA mapping, XDP, AF_XDP, and net DIM.
- libeth helpers provide TX/RX queue element abstractions, page-pool allocation/recycling, XDP buffer handling, packet completion, and cacheline assertions.
- Virtchnl control-plane helpers such as `idpf_send_config_queue_set_msg()`, `idpf_send_enable_queue_set_msg()`, `idpf_send_disable_queue_set_msg()`, `idpf_send_get_set_rss_key_msg()`, and `idpf_send_get_set_rss_lut_msg()` are external to this file.
- Device-specific register operations are injected through `vport->adapter->dev_ops.reg_ops.intr_reg_init`.

## Integration Points

- The netdev transmit hook should call `idpf_tx_start()`, while TX timeout handling calls `idpf_tx_timeout()`.
- Queue creation and teardown are coordinated with vport creation/removal through the exported queue and interrupt allocation/init/enable/deinit/release functions.
- Split-queue NAPI is implemented here; single-queue NAPI and single-queue TX/RX allocation helpers (`idpf_vport_singleq_napi_poll()`, `idpf_tx_singleq_frame()`, `idpf_rx_singleq_buf_hw_alloc_all()`) are declared in `idpf_txrx.h` and referenced here as external implementations.
- XDP and AF_XDP integrate through `idpf_xdp_*`, `idpf_xsk*`, `libeth_xdp_*`, and queue flags copied from the vport XDP program.
- PTP timestamping integrates with `idpf_ptp_*` helpers and uses queued work to retrieve TX timestamp completions.
- VF/PF-specific register code plugs into interrupt initialization through the adapter dev ops; for VF, those ops are installed in `idpf_vf_dev.c`.

## Risks

- Generation-bit accounting is critical across RX descriptors, TX completion queues, TX flow-scheduler refill queues, and RX refill queues. Any missed flip or inconsistent restore on rollback can stall queues, leak buffer IDs, or process stale descriptors.
- Split TX flow scheduling has multiple resource constraints: descriptor space, completion queue pressure, and refill queue buffer IDs. The stop/wake logic must stay aligned with `IDPF_TX_COMPLQ_PENDING()` and BQL.
- DMA mapping rollback in `idpf_tx_splitq_map()` must preserve tail, next-to-use, and refill queue state. Regressions can leak mappings or tags.
- Header split overflow handling copies data from payload to header buffers. It depends on valid page-backed buffers and correct offset updates, especially with XDP enabled.
- `idpf_vport_intr_map_vector_to_qs()` assumes queue/vector allocation sizes match the computed per-vector limits; count mismatches can corrupt vector queue arrays.
- Several routines rely on external single-queue, XDP/XSK, PTP, and virtchnl helpers. Bugs in those contracts can surface here as queue setup failures or data-path stalls.
- The completion queue marker wait polls with a timeout; a missed marker avoids a hard hang but may leave disable/destroy sequencing ambiguous.

## Test/Build Signals

- Useful build signals are a kernel or module build that includes the IDPF driver with `CONFIG_IDPF`, plus variants with `CONFIG_PTP_1588_CLOCK`, XDP, and AF_XDP enabled.
- Compile coverage should catch descriptor-layout, enum, and helper signature drift because this file directly touches many virtchnl descriptor fields and libeth helpers.
- Runtime signals include vport bring-up/tear-down, queue model negotiation for split and single queues, `request_irq()` success, NAPI registration, successful queue enable/disable virtchnl messages, and absence of TX timeout resets.
- Data-path testing should cover regular TX/RX, fragmented SKBs larger than 16 KiB, TSO, checksum offload, RSS distribution, RSC/GRO HW, header split, XDP pass/drop/tx, AF_XDP queue switching, and PTP TX/RX timestamp paths.
- Stress tests should watch queue statistics for `dma_map_errs`, `bad_descs`, `hw_csum_err`, `hsplit_buf_ovf`, `q_busy`, `skb_drops`, and completion queue pressure while cycling queue-pair enable/disable.
