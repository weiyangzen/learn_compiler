# Research: sources/linux/drivers/net/ethernet/intel/idpf/idpf_txrx.h

## Purpose

`idpf_txrx.h` defines the TX/RX contract for the IDPF driver. It provides queue-size limits, descriptor-count defaults, ring index helpers, TX offload parameters, queue flags, interrupt register state, software queue structures, queue group structures, inline descriptor builders, and prototypes for vport queue, interrupt, RSS, TX, RX, and queue-pair control functions.

## Important APIs and Data Structures

- Constants describe queue and descriptor limits: `IDPF_LARGE_MAX_Q`, `IDPF_MAX_Q`, `IDPF_MIN_Q`, `IDPF_MAX_QIDS`, `IDPF_MIN_TXQ_DESC`, `IDPF_MIN_RXQ_DESC`, `IDPF_MAX_TXQ_DESC`, `IDPF_MAX_RXQ_DESC`, default single/split queue group sizes, completion queue counts, buffer queue counts, reserved vector counts, and default descriptor counts.
- RX buffer safety and ring helpers include `IDPF_RX_BUFQ_DESC_COUNT()`, `IDPF_RX_BUFQ_WORKING_SET()`, `IDPF_RX_BUMP_NTC()`, `IDPF_SINGLEQ_BUMP_RING_IDX()`, buffer strides, low-watermark values, and RX descriptor EOF masks.
- TX resource helpers include `IDPF_DESC_UNUSED()`, `IDPF_TX_COMPLQ_OVERFLOW_THRESH()`, `IDPF_TX_COMPLQ_PENDING()`, `IDPF_TX_DESC_NEEDED`, `IDPF_TX_MAX_DESC_DATA`, `IDPF_TX_MAX_DESC_DATA_ALIGNED`, `IDPF_TX_WAKE_THRESH`, and `IDPF_TX_SPLITQ_RE_MIN_GAP`.
- `struct idpf_tx_offload_params` carries per-packet TX offload state such as TSO flags, MSS, segment count, header length, context descriptor parameters, and descriptor command bits.
- `struct idpf_tx_splitq_params` carries split-queue descriptor type, EOP command, completion/tag value, offload parameters, and rollback state for descriptor/refill rings.
- `enum idpf_queue_flags_t` defines queue-local flags for generation checking, refill generation checking, flow scheduling, software marker, CRC, RSC, header split, PTP, no-IRQ queues, XDP, and XSK.
- `struct idpf_intr_reg` and `struct idpf_vec_regs` hold device-specific interrupt register pointers, masks, shifts, and vector register offsets.
- `struct idpf_q_vector` groups queue pointers, interrupt registers, NAPI state, dynamic interrupt moderation state, vector identity, and XSK wakeup state.
- Queue structures are split by role: `struct idpf_rx_queue`, `struct idpf_tx_queue`, `struct idpf_buf_queue`, `struct idpf_compl_queue`, and `struct idpf_sw_queue`.
- Grouping structures `struct idpf_rxq_set`, `struct idpf_bufq_set`, `struct idpf_rxq_group`, and `struct idpf_txq_group` model single-queue and split-queue relationships.
- Inline helpers include `idpf_q_vector_to_mem()`, `idpf_size_to_txd_count()`, `idpf_tx_singleq_build_ctob()`, `idpf_tx_splitq_build_desc()`, `idpf_vport_intr_set_wb_on_itr()`, and `idpf_tx_splitq_get_free_bufs()`.
- Public prototypes cover queue allocation/release, interrupt allocation/init/enable/deinit/release, RSS, queue-pair switching, TX start/drop/timeout/resource counting/TSO, RX buffer initialization, and RX skb field processing.

## Control Flow

The header does not implement a full control flow, but it defines the state shape used by the implementation. Vport setup code calculates queue counts and descriptor counts, allocates queue groups, allocates descriptors, maps queues to `idpf_q_vector` instances, registers NAPI, initializes device-specific interrupt registers, and enables interrupts.

On TX, netdev transmit code uses `idpf_tx_start()` and either single-queue or split-queue descriptor builders. Split queue state flows through `idpf_tx_splitq_params` and `idpf_tx_offload_params`, while `idpf_tx_splitq_build_desc()` dispatches to queue-based or flow-scheduling descriptor format builders. `IDPF_DESC_UNUSED()`, `IDPF_TX_COMPLQ_PENDING()`, and refill queue helpers decide whether a TX queue has enough resources.

On RX, `idpf_rx_queue` either owns a single-queue descriptor ring and page pool state or points to split-queue buffer queue sets and NAPI/XDP state. Split queues return consumed buffer IDs through `idpf_sw_queue` refill rings; buffer queues later allocate pages and repost descriptors to hardware.

Interrupt control is vector-centric. `idpf_q_vector` owns arrays of RX/TX/buffer/completion queues plus `struct idpf_intr_reg`; the implementation writes ITR and dynamic-control registers using the masks and pointers stored here. The `idpf_vport_intr_set_wb_on_itr()` inline helper switches a vector into writeback-on-ITR mode while NAPI continues polling.

## Dependencies

- Linux headers: `<linux/dim.h>`, `<net/libeth/cache.h>`, `<net/libeth/types.h>`, `<net/netdev_queues.h>`, `<net/tcp.h>`, and `<net/xdp.h>`.
- IDPF descriptor headers: `idpf_lan_txrx.h` and `virtchnl2_lan_desc.h`.
- Core driver types such as `struct idpf_vport`, `struct idpf_adapter`, `struct idpf_q_vec_rsrc`, `struct idpf_rss_data`, `struct idpf_vport_max_q`, `struct idpf_ptp_vport_tx_tstamp_caps`, and `struct idpf_queue_set` are declared elsewhere and used by pointer here.
- libeth types are central: `libeth_sqe`, `libeth_fqe`, `libeth_rx_pt`, `libeth_xdp_buff_stash`, `libeth_xdp_buff`, and related page-pool/XDP abstractions.
- Virtchnl descriptor and capability macros define descriptor IDs, queue models, command bits, completion bits, RX status bits, and ITR indexes.

## Integration Points

- `idpf_txrx.c` is the primary implementation consumer of this header for split-queue lifecycle and data path code.
- Other IDPF files implement or call the single-queue functions declared here, including `idpf_vport_singleq_napi_poll()`, `idpf_tx_singleq_frame()`, and `idpf_rx_singleq_buf_hw_alloc_all()`.
- Device-specific PF/VF files provide register initialization callbacks that fill `struct idpf_intr_reg` instances used by the inline interrupt helpers and exported interrupt functions.
- XDP and AF_XDP integration depends on the XDP/XSK flags and queue fields embedded in RX, TX, and buffer queue structures.
- PTP integration uses queue fields for cached timestamp capabilities, per-RX cached PHC time, and TX timestamp work.
- Netdev and ethtool integration consumes statistics structures and queue coalescing/ITR state through the queues and q_vectors defined here.

## Risks

- Several queue structs use unions to share storage between single-queue, split-queue, XDP, XSK, and flow-scheduler roles. Callers must only read fields valid for the active queue model and flags.
- The descriptor count macros encode hardware assumptions, especially the RX completion queue versus buffer queue invariant. Changing defaults or queue counts without preserving `IDPF_RX_BUFQ_DESC_COUNT()` can cause descriptor overwrite and stalled RX.
- Ring helpers assume descriptor counts and strides are properly aligned. Misconfigured counts can break generation-bit and tail-write behavior.
- `idpf_queue_*` flag macros operate on embedded bitmaps without runtime type checks; misuse across queue types can silently corrupt behavior.
- Cacheline layout assertions are part of the ABI/performance contract for hot path structures. Adding fields or changing unions can fail builds or degrade data-path locality.
- `idpf_q_vector_to_mem()` depends on `q_vector->napi.config->affinity_mask`; it should only be used after NAPI config exists.

## Test/Build Signals

- A successful compile of files including this header validates struct definitions, cacheline assertions, descriptor macros, and inline helper signatures.
- Building both split and single queue code paths is important because the header exposes both models and shares structures through unions.
- Config coverage should include XDP, AF_XDP, PTP, GRO/RSC, header split, and dynamic interrupt moderation because the corresponding fields are compiled into common queue structs.
- Runtime validation should monitor queue allocation, interrupt registration, XDP program attach/detach, XSK pool setup, TX timestamp capability setup, and RX timestamp propagation to confirm the shared structures are initialized consistently.
