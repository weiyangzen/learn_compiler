# Research: sources/linux/drivers/infiniband/hw/hfi1/ipoib_tx.c

## Purpose
`ipoib_tx.c` implements accelerated IPoIB transmit over HFI1 SDMA. It manages per-netdev transmit queues, a circular pool of `ipoib_txreq` objects, IB UD header construction, SDMA descriptor submission, NAPI-based completion cleanup, queue stop/wake flow control, and TX timeout diagnostics.

## Important APIs and Data Structures
- `hfi1_ipoib_send()` is the RDMA netdev transmit callback. It validates MTU, builds transmit parameters, chooses the per-queue `hfi1_ipoib_txq`, and sends either a single request or a batched list.
- `struct ipoib_txparms` carries per-packet transmit context: device, AH attributes, port, TX queue, flow tuple, destination QPN, header size, and entropy.
- `struct hfi1_ipoib_txq` is managed through fields visible here: `tx_ring`, `tx_list`, `wait`, `sde`, `flow`, `napi`, `q_idx`, and `pkts_sent`.
- `struct hfi1_ipoib_circ_buf` stores the circular TX request pool with `head`, `tail`, `sent_txreqs`, `complete_txreqs`, `avail`, and atomic stop reasons.
- `hfi1_ipoib_txreq_init()` and `hfi1_ipoib_txreq_deinit()` allocate and free per-queue TX rings, SDMA headers, NAPI objects, and iowait state.
- `hfi1_ipoib_napi_tx_enable()`, `hfi1_ipoib_napi_tx_disable()`, and `hfi1_ipoib_tx_timeout()` are lifecycle and diagnostic hooks called from `ipoib_main.c`.

## Control Flow
- TX starts in `hfi1_ipoib_send()`, which drops packets larger than `rn->mtu + HFI1_IPOIB_ENCAP_LEN`.
- The transmit path derives service channel from SL, queue mapping from the SKB, destination QPN from the caller, and entropy from the transport header or queue mapping.
- `hfi1_ipoib_send_dma_common()` reserves a ring entry, fills `ipoib_txreq`, builds LRH/GRH/BTH/DETH/PBC headers, and appends SKB linear and fragment payloads to an SDMA request.
- Single-packet sends advance the ring tail and call `sdma_send_txreq()`.
- Batched sends add requests to `tx_list` and flush through `sdma_send_txlist()` when `netdev_xmit_more()` is false or when flow changes force a flush.
- SDMA completion sets `tx->sdma_status`, publishes `tx->complete`, and schedules TX NAPI.
- `hfi1_ipoib_poll_tx_ring()` consumes completed ring entries, updates stats, frees SKBs, cleans SDMA descriptors, advances the head with release ordering, and wakes stopped queues when below the low watermark.
- Descriptor starvation queues the TX queue on SDMA `dmawait`; wakeup schedules high-priority work to flush pending requests and clear the no-descriptor stop condition.

## Dependencies
- Includes `sdma.h`, `verbs.h`, `trace_ibhdrs.h`, `ipoib.h`, and `trace_tx.h`.
- Uses Linux circular buffer helpers, NAPI TX polling, per-netdev queue stop/wake APIs, SKB fragment iteration, and atomic counters.
- Calls HFI1 SDMA APIs such as `sdma_txinit()`, `sdma_txadd_kvaddr()`, `sdma_txadd_page()`, `sdma_send_txreq()`, `sdma_send_txlist()`, `sdma_select_engine_sc()`, and `sdma_txclean()`.
- Uses HFI1 IB header helpers including `hfi1_make_grh()`, `hfi1_make_ib_hdr()`, `create_pbc()`, `sc_to_vlt()`, and `mask_psn()`.

## Integration Points
- `ipoib_main.c` installs `hfi1_ipoib_send()` and `hfi1_ipoib_tx_timeout()` into `struct rdma_netdev`.
- `hfi1_ipoib_txreq_init()` is called during RDMA netdev setup, and NAPI enable/disable follows interface open/stop.
- The SDMA engine wait path integrates with `iowait` so descriptor availability can restart network subqueues.
- Header construction depends on AH attributes supplied by upper IPoIB/RDMA addressing and on private state such as P_Key and Q_Key maintained by `ipoib_main.c`.

## Risks
- The ring uses lockless head/tail publication and completion flags with acquire/release barriers; incorrect ordering would leak or double-use TX entries.
- Queue stop accounting combines independent reasons (`ring_full` and `no_desc`) through `tx_ring.stops`; missed wakeups would leave subqueues stopped.
- Flow changes must flush batched TX lists before changing SDMA engine selection; failure here could submit packets on an engine chosen for a previous flow.
- Error returns from SDMA submission are partly asynchronous: `-EBUSY` and `-ECOMM` are treated as queued/progressing, while other errors mark requests complete for NAPI cleanup.
- Header construction encodes UD-specific BTH/DETH fields and assumes 9B packet format for IPoIB.

## Test and Build Signals
- Build coverage requires HFI1 SDMA, tracepoints, RDMAVT AH conversion, and IPoIB private structures to remain API-compatible.
- Runtime signals include clean transmit stats, no TX timeout logs, correct queue stop/wake behavior under descriptor pressure, and no warnings from nonzero SDMA completion status.
- Stress tests should include many TX queues, `netdev_xmit_more()` batching, MTU-bound packets, fragmented SKBs, multicast/unicast AHs with and without GRH, and interface down while TX is queued.
