# Research: sources/linux/drivers/net/ethernet/intel/idpf/idpf_virtchnl.c

## Purpose
`idpf_virtchnl.c` is the IDPF driver's main Virtchnl2 control-plane implementation. It initializes and tears down mailbox communication, sends synchronous and asynchronous virtchnl transactions, handles control-plane replies and events, negotiates device capabilities, creates/configures/enables vports and queues, manages vectors, RSS, MAC filters, promiscuous mode, loopback, flow steering, LAN MMIO mappings, and exposes the RDMA IDC virtchnl send hook.

## Important APIs/data structures
- `struct idpf_vc_xn_manager` owns a fixed ring of `struct idpf_vc_xn` transactions plus a free bitmap, salt, and bitmap lock. Cookies combine transaction index and salt through `IDPF_VC_XN_IDX_M` and `IDPF_VC_XN_SALT_M`.
- `idpf_vc_xn_exec()` is the central send/receive API. Callers pass `struct idpf_vc_xn_params` with opcode, send buffer, optional receive buffer, timeout, and optional async callback.
- `idpf_send_mb_msg()` and `idpf_recv_mb_msg()` are the default mailbox send and receive entry points over `adapter->hw.asq` and `adapter->hw.arq`.
- `idpf_alloc_queue_set()` builds a flexible `struct idpf_queue_set` used by queue config, enable/disable, and vector map/unmap helpers.
- Public send helpers include vport lifecycle, queue lifecycle, vector allocation, stats, RSS LUT/key, loopback, MAC filters, promiscuous mode, flow steering, and RDMA IDC wrappers.
- The file converts many Virtchnl2 ABI structs from `virtchnl2.h` into driver state: `virtchnl2_create_vport`, `virtchnl2_queue_reg_chunks`, `virtchnl2_config_{tx,rx}_queues`, `virtchnl2_del_ena_dis_queues`, `virtchnl2_queue_vector_maps`, and PTYPE records.

## Control flow
Mailbox setup starts in `idpf_init_dflt_mbx()`, which asks device-specific register ops to initialize control-queue register info, creates TX/RX mailbox queues, finds them in the hardware control-queue list, and moves the adapter to version checking. `idpf_vc_core_init()` allocates and initializes the transaction manager, runs the version/capability state machine, obtains or calculates LAN MMIO regions, maps them, allocates vport storage, starts mailbox/service work, requests interrupts, obtains PTYPE tables, initializes PTP, initializes queue availability, and schedules vport init work.

`idpf_vc_xn_exec()` pops a free transaction, records reply storage and state, sends the mailbox message with a salt/index cookie, and either returns immediately for async requests or waits for completion. `idpf_recv_mb_msg()` receives one control-queue message at a time, dispatches events to `idpf_recv_event_msg()` and ordinary replies to `idpf_vc_xn_forward_reply()`, then reposts the RX buffer. Reply forwarding validates cookie bounds, salt, opcode, and control-plane return value before copying the payload into the caller buffer and completing the waiter. Async replies are passed to an optional callback and then the transaction is released.

Queue and vport flows are built from smaller message-format helpers. Vport creation populates a `virtchnl2_create_vport`, sends `VIRTCHNL2_OP_CREATE_VPORT`, stores the returned buffer, then `idpf_vport_init()` copies queue chunks, queue models, vport id, RSS sizes, MAC, MTU, DIM profiles, queue counts, vector indexes, and optional PTP timestamp capabilities. Queue configuration first materializes driver queue pointers into Virtchnl2 chunks, sends TX and RX config messages in bounded chunks, then enable/disable and map/unmap helpers build queue chunk or queue-vector arrays and send them through `idpf_send_chunked_msg()`.

## Dependencies
This file depends on `idpf.h` for adapter, vport, queue, workqueue, state, feature, reset, and allocation helpers; `idpf_virtchnl.h` for transaction and public prototypes; `idpf_ptp.h` for PTP init/release and optional secondary mailbox routing; `virtchnl2.h` and `virtchnl2_lan_desc.h` for the wire ABI; the IDPF control queue API for `idpf_ctlq_*`; PCI and DMA APIs for mailbox buffers and BAR mapping; and libeth RX helpers for PTYPE lookup generation.

## Integration points
The file is the common control-plane service layer consumed by vport setup, ethtool RSS/filter paths, netdev stats, SR-IOV control, PTP support, XDP queue setup indirectly through queue configuration, and IDC/RDMA auxiliary drivers through `idpf_idc_rdma_vc_send_sync()`. `idpf_recv_event_msg()` integrates CP link-change events with the netdev carrier and TX queue state. `idpf_prepare_ptp_mb_msg()` redirects supported PTP opcodes to a secondary peer mailbox when PTP capability negotiation made that route valid.

## Risks
The transaction manager is concurrency-sensitive: stale replies are dropped by salt/index validation, but timeout/reuse races still rely on strict state transitions and the mailbox receive path calling `complete()` outside the transaction lock. Async callers must not use stack-backed receive buffers, and callback code must tolerate malformed payload sizes. Variable-length CP replies must be checked with `struct_size()` and mailbox buffer limits; missing or off-by-one checks can corrupt state or reject valid CP data. Queue accounting must match split/single queue models exactly, or the driver may program wrong queue IDs, tail registers, or interrupt vectors. Capability and descriptor fallback behavior is also risky because it changes what descriptors and features the datapath later assumes are valid.

## Test/build signals
Build coverage should include `CONFIG_IDPF`, `CONFIG_IDPF_SINGLEQ` both enabled and disabled where possible, `CONFIG_PTP_1588_CLOCK`, SR-IOV support, and RDMA IDC export consumers. Useful runtime signals are successful version/capability negotiation, no transaction timeout notices, successful `GET_PTYPE_INFO`, queue add/config/enable and vector map operations, link-change events updating carrier, RSS get/set paths, MAC filter async error handling, and clean `idpf_vc_core_deinit()` during reset and remove.
