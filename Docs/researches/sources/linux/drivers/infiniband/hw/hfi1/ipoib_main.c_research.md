# Research: sources/linux/drivers/infiniband/hw/hfi1/ipoib_main.c

## Purpose
`ipoib_main.c` is the HFI1 glue layer that lets RDMA core allocate an accelerated IPoIB `rdma_netdev` backed by HFI1 receive contexts and SDMA transmit queues. It wraps the base IPoIB netdevice operations, registers each IPoIB netdevice by QPN-derived identifier in the HFI1 netdev receive table, and wires multicast, P_Key, TX, RX, and destructor callbacks into the RDMA netdev allocation path.

## Important APIs and Data Structures
- `hfi1_ipoib_rn_get_params()` is the exported entry point used by the RDMA netdev allocator. It rejects unsupported netdev types, disabled AIP capability, missing netdev contexts, and invalid ports before returning queue counts and `hfi1_ipoib_setup_rn()`.
- `hfi1_ipoib_setup_rn()` populates `struct rdma_netdev` callbacks: `send`, `tx_timeout`, multicast attach/detach, and `set_id`.
- `struct hfi1_ipoib_dev_priv` is filled with the HFI1 device, IB device, port, netdevice, saved original `netdev_ops`, P_Key, and later the live QP.
- `qpn_from_mac()` derives the IPoIB QPN identifier from bytes 1 through 3 of the netdevice MAC address.
- `hfi1_ipoib_netdev_ops` only overrides init, uninit, open, and stop, delegating other operations to the saved original IPoIB ops.

## Control Flow
- Initialization calls the original `ndo_init()`, then inserts the netdevice in `hfi1_netdev_rx.dev_tbl` with the QPN ID. On failure it calls the original `ndo_uninit()`.
- Uninitialization removes the QPN entry from the HFI1 netdev table and then delegates to the original uninit path.
- Open delegates to the original `ndo_open()`, looks up the corresponding `rvt_qp` under RCU, takes a reference, enables HFI1 netdev receive queues, and enables TX NAPI for every transmit queue.
- Stop disables TX NAPI and receive queues, drops the cached QP reference, and calls the original `ndo_stop()`.
- Multicast attach/detach performs the same QPN lookup and then calls `ib_attach_mcast()` or `ib_detach_mcast()` against the located QP.
- Destructor tears down HFI1 TX request resources and RX queue resources that were created during setup.

## Dependencies
- Includes `ipoib.h` and `hfi.h`.
- Calls HFI1 netdev RX table and queue helpers from `netdev_rx.c`.
- Calls IPoIB RX/TX setup and teardown helpers from `ipoib_rx.c` and `ipoib_tx.c`.
- Uses RDMAVT QP lookup and reference helpers through `rvt_lookup_qpn()`, `rvt_get_qp()`, and `rvt_put_qp()`.
- Uses RDMA core `rdma_netdev`, P_Key query, and multicast APIs.

## Integration Points
- This file is the bridge between RDMA netdev allocation and the HFI1-specific netdev acceleration path.
- `hfi1_ipoib_setup_rn()` installs HFI1 callbacks but preserves the previous IPoIB netdev ops so base behavior still executes.
- The QPN-to-netdevice mapping is consumed by the receive path to deliver packets to the correct VLAN/IPoIB netdevice.
- Queue counts returned to RDMA core are derived from `dd->num_sdma` and `dd->num_netdev_contexts`, so they must match resources allocated by the HFI1 device setup.

## Risks
- `qpn_from_mac()` assumes the IPoIB MAC encoding remains stable; a MAC layout change would break QP lookup and receive table indexing.
- Open failure after original `ndo_open()` must stop the device to avoid leaving the base IPoIB state running without an HFI1 QP.
- The RX data-table insertion and removal use the MAC-derived QPN; address changes outside this control path would desynchronize lookup.
- Multicast attach updates `priv->qkey` only when `set_qkey` is requested; stale Q_Key state would affect later UD transmit headers.

## Test and Build Signals
- Build coverage comes from compiling HFI1 with AIP/IPoIB support; missing symbols would surface across `ipoib.h`, `netdev.h`, and RDMA netdev APIs.
- Runtime signals include successful RDMA netdev allocation, IPoIB interface open/close, multicast join/leave, and correct cleanup through the netdevice private destructor.
- Error paths can be exercised by disabling AIP, using invalid ports, exhausting receive contexts, or forcing QP lookup failure on open.
