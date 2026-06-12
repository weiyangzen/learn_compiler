# Research: sources/linux/drivers/infiniband/hw/hfi1/ipoib.h

## Purpose

`ipoib.h` declares HFI1 IP-over-InfiniBand support structures and entry points. It bridges the HFI1 hardware driver, RDMA netdev allocation, Linux networking, SDMA transmit requests, NAPI transmit completion, and receive SKB preparation.

## Important APIs and Data Structures

- `union hfi1_ipoib_flow` packs a transmit queue and service class (`sc5`) into a 16-bit flow key used to detect flow changes.
- `struct ipoib_txreq` wraps an `sdma_txreq` with an HFI1 SDMA header pointer, completion/status fields, owning private data, transmit queue, and SKB.
- `struct hfi1_ipoib_circ_buf` is a cacheline-conscious circular buffer for transmit requests completed/reaped by NAPI, with counters for sent/completed txreqs, availability, stops, ring-full events, and descriptor shortages.
- `struct hfi1_ipoib_txq` is per-netdev-TX-queue state: NAPI object, private pointer, SDMA engine, pending transmit list, current flow, queue index, `pkts_sent`, embedded `iowait`, and transmit ring.
- `struct hfi1_ipoib_dev_priv` stores device/netdev/IB-device pointers, TX queues, original netdev ops, QP, qkey, pkey, pkey index, and port number.
- `struct hfi1_ipoib_rdma_netdev` embeds `struct rdma_netdev` first, followed by HFI1 private data for RDMA netdev integration.

## Control Flow

The header itself declares the control surface. RDMA netdev allocation asks `hfi1_ipoib_rn_get_params()` for allocation parameters. Initialization paths allocate TX request pools with `hfi1_ipoib_txreq_init()`, RX queues with `hfi1_ipoib_rxq_init()`, and enable TX NAPI with `hfi1_ipoib_napi_tx_enable()`.

Transmit paths call `hfi1_ipoib_send()` with a netdev, SKB, address handle, and destination QPN. Per-queue state selects an SDMA engine, uses `iowait` for resource shortages, queues requests in `tx_list`/ring state, and later reaps completions through NAPI. Receive paths call `hfi1_ipoib_prepare_skb()` to turn HFI1 netdev RX queue data into an SKB. Timeout handling enters `hfi1_ipoib_tx_timeout()`.

## Dependencies

The header depends on Linux networking (`net_device`, `sk_buff`, NAPI), list/atomic/slab/types headers, IPoIB link-layer definitions, RDMA verbs/netdev types, and local HFI1 headers `hfi.h`, `iowait.h`, and `netdev.h`. It also depends on SDMA request types through `iowait.h` and local SDMA headers included by `hfi.h`.

## Integration Points

- IPoIB transmit implementation files consume `ipoib_txreq`, `hfi1_ipoib_txq`, and `hfi1_ipoib_circ_buf`.
- Netdev registration code uses `hfi1_ipoib_rn_get_params()` and `hfi1_ipoib_priv()` to bind RDMA netdev storage to HFI1 private state.
- Receive netdev code produces `hfi1_netdev_rxq` data that `hfi1_ipoib_prepare_skb()` wraps into SKBs.
- SDMA scheduling and backpressure use the embedded `struct iowait` in each TX queue.
- RDMA/IB state is represented by `ib_device`, `rvt_qp`, QKey, PKey, and PKey index fields.

## Risks

- `struct hfi1_ipoib_rdma_netdev` requires `struct rdma_netdev` to remain first so casts through `netdev_priv()` and RDMA netdev expectations are valid.
- The circular buffer splits producer/consumer fields by cacheline; changing layout can hurt performance or reintroduce false sharing.
- TX completion and NAPI paths must keep `sent_txreqs`, `complete_txreqs`, `head`, `tail`, and `avail` consistent under concurrent networking load.
- `union hfi1_ipoib_flow` uses packed fields and endian-sensitive interpretation as a `u16`; code comparing `as_int` must match construction assumptions.
- IPoIB send paths need correct PKey/QKey/QP/address handling or traffic can be dropped by fabric partition enforcement.

## Test and Build Signals

- Build coverage should catch RDMA netdev API changes, netdev/NAPI signature drift, and SDMA/iowait type changes.
- Runtime signals include successful RDMA netdev allocation, TX request pool initialization, TX NAPI enable/disable, SKB transmit completion, RX SKB preparation, and timeout recovery.
- Stress should cover multi-queue transmit, SDMA descriptor shortages, ring-full handling, flow changes, netdev teardown with active NAPI, and PKey/QKey misconfiguration.
