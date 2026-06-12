# Research: sources/linux/drivers/net/ethernet/intel/ice/ice_base.c

## Purpose

`ice_base.c` implements the low-level VSI queue bring-up and tear-down paths for the Intel ICE Ethernet driver. It allocates queue vectors, assigns PF-global queue IDs to VSI-local queues, programs Rx and Tx queue contexts, maps rings to MSI-X vectors, configures interrupt throttling, and provides single queue-pair enable/disable helpers used by runtime queue reconfiguration paths such as XDP/XSK changes and resets.

The file sits above the common Admin Queue and context-packing routines in `ice_common.c`: it prepares driver-side ring/VSI state, then calls common helpers to write Rx contexts or ask firmware to add, disable, and configure Tx queues.

## Important APIs/Data Structures

- `__ice_vsi_get_qs()` assigns PF queue bitmap entries to a VSI, first trying a contiguous range and falling back to scattered allocation.
- `ice_vsi_cfg_single_rxq()` and `ice_vsi_cfg_rxqs()` configure one or all Rx rings, including page-pool/XSK setup, XDP Rx queue registration, Rx context programming, and descriptor/buffer initialization.
- `ice_vsi_cfg_single_txq()`, `ice_vsi_cfg_lan_txqs()`, and `ice_vsi_cfg_xdp_txqs()` configure LAN and XDP Tx queues through firmware scheduler commands.
- `ice_vsi_alloc_q_vectors()`, `ice_vsi_map_rings_to_vectors()`, and `ice_vsi_free_q_vectors()` manage `struct ice_q_vector` allocation, ring assignment, NAPI registration, and MSI-X ownership.
- `ice_cfg_itr()`, `ice_cfg_txq_interrupt()`, `ice_cfg_rxq_interrupt()`, and `ice_trigger_sw_intr()` program interrupt throttling, queue-to-vector causes, and synthetic interrupts.
- `ice_vsi_ctrl_one_rx_ring()` and `ice_vsi_wait_one_rx_ring()` manipulate `QRX_CTRL` enable request/status bits and wait for hardware state changes.
- `ice_vsi_stop_tx_ring()`, `ice_fill_txq_meta()`, `ice_qp_dis()`, and `ice_qp_ena()` implement queue-pair stop/start sequencing.
- Key structures include `struct ice_vsi`, `struct ice_pf`, `struct ice_hw`, `struct ice_q_vector`, `struct ice_tx_ring`, `struct ice_rx_ring`, `struct ice_tlan_ctx`, `struct ice_rlan_ctx`, `struct ice_txtime_ctx`, `struct ice_txq_meta`, and `struct ice_qs_cfg`.

## Control Flow

Queue assignment begins in `__ice_vsi_get_qs()`. It calls `__ice_vsi_get_qs_contig()` under the queue bitmap mutex and records PF queue IDs into the VSI map when a contiguous range exists. If that fails, it switches `mapping_mode` to `ICE_VSI_MAP_SCATTER`, bounds `q_count` by `scatter_count`, and calls `__ice_vsi_get_qs_sc()` to claim individual free bits. The scattered error path clears any partial allocation.

Vector allocation flows through `ice_vsi_alloc_q_vectors()`, which allocates one `struct ice_q_vector` per configured vector. `ice_vsi_alloc_q_vector()` initializes ITR defaults, handles special VF/control/LB vector ownership cases, allocates an IRQ for normal VSIs, registers NAPI when the netdev already exists, and stores the vector in `vsi->q_vectors`. `ice_vsi_map_rings_to_vectors()` then divides remaining Tx and Rx rings across the available vectors and chains rings through each vector's Tx/Rx containers; XDP rings are mapped separately when enabled.

Rx configuration runs from `ice_vsi_cfg_rxqs()` to `ice_vsi_cfg_rxq()`. For PF/SF/LB VSIs it selects any XSK pool, prepares XDP buffer or page-pool resources, registers `xdp_rxq_info`, and creates header-split pools when needed. `ice_setup_rx_ctx()` builds `struct ice_rlan_ctx` from ring state, chooses descriptor format, VLAN tag behavior, buffer sizes, split-header settings, max frame limit, prefetch settings, switchdev metadata handling, and calls `ice_write_rxq_ctx()`. Non-VF queues also get a memory-mapped tail register pointer.

Tx configuration runs through `ice_vsi_cfg_txqs()` to `ice_vsi_cfg_txq()`. The function configures XPS once per ring, builds a `struct ice_tlan_ctx` via `ice_setup_tx_ctx()`, packs it into the firmware queue group buffer, sets the queue doorbell pointer, calculates a queue handle relative to the TC or channel, and calls `ice_ena_vsi_txq()`. On success it records the returned queue TEID. If Tx time is enabled, it allocates a timestamp ring, builds a `struct ice_txtime_ctx`, and calls `ice_aq_set_txtimeq()`; failures unwind by freeing timestamp state and disabling the just-added LAN Tx queue.

Queue-pair disable in `ice_qp_dis()` synchronizes networking, drops carrier, stops the netdev subqueue, disables queue vector IRQ/NAPI, stops LAN and optional XDP Tx rings, disables the Rx ring without waiting, cleans rings, and resets ring stats. Queue-pair enable in `ice_qp_ena()` reverses this: configure LAN/XDP Tx queues, configure the Rx queue, program MSI-X, enable the Rx ring with waiting, re-enable NAPI/IRQ, synchronize so NAPI sees XSK changes, and restart carrier/subqueue only if `ice_get_link_status()` reports link up.

## Dependencies

This file includes `ice_base.h`, `ice_lib.h`, `ice_dcb_lib.h`, `ice_sriov.h`, `<net/xdp_sock_drv.h>`, and `<linux/net/intel/libie/rx.h>`. It depends heavily on driver-local ring/VSI helpers, XDP/XSK APIs, Linux NAPI/netdev APIs, bitmap utilities, MMIO register accessors (`rd32`, `wr32`, `writel`, `ice_flush`), and common ICE Admin Queue functions from `ice_common.c`/`ice_common.h`.

Important cross-file dependencies include `ice_write_rxq_ctx()`, `ice_pack_txq_ctx()`, `ice_pack_txtime_ctx()`, `ice_aq_set_txtimeq()`, `ice_ena_vsi_txq()`, `ice_dis_vsi_txq()`, and `ice_get_link_status()` from the common layer, plus queue vector IRQ helpers, ring clean/allocation helpers, XDP ring mapping, VF control VSI helpers, and scheduler/channel state from other ICE modules.

## Integration Points

The exported functions declared in `ice_base.h` are consumed by higher-level VSI setup, rebuild, reset, XDP, AF_XDP, interrupt, and netdev paths. `ice_vsi_cfg_lan_txqs()` and `ice_vsi_cfg_rxqs()` are core VSI start operations, while the single-queue and queue-pair functions support partial queue changes without rebuilding the entire VSI.

The file bridges software ring state to hardware and firmware state. Rx queues are programmed directly through MMIO queue context registers via `ice_write_rxq_ctx()`. Tx queues are added and removed through firmware Admin Queue scheduler commands via `ice_ena_vsi_txq()` and `ice_dis_vsi_txq()`. Interrupt setup links per-ring causes to MSI-X vectors using `QINT_TQCTL`, `QINT_RQCTL`, `GLINT_CTL`, and dynamic interrupt control registers.

It also integrates with Linux networking interfaces: NAPI registration/deletion, XPS affinity masks, netdev carrier/subqueue state, `synchronize_net()`, XDP Rx queue metadata, page pools, and AF_XDP zero-copy pools.

## Risks

Queue bitmap allocation must remain balanced. The scattered allocation error path clears claimed PF queues, but mistakes in `vsi_map_offset` or q-count truncation would cause queue aliasing or leaks.

Rx setup has multiple resource layers: XSK pool registration, page-pool creation, XDP Rx queue registration, Rx context programming, and buffer allocation. Error paths must destroy page-pool state exactly once and avoid leaving registered XDP metadata behind.

Tx setup interacts with firmware scheduler state. If timestamp ring setup fails after the LAN Tx queue is enabled, the unwind path must use the same VSI index, TC, queue handle, queue ID, TEID, and VM/VF number used during add. Any mismatch risks orphaning firmware scheduler nodes.

Interrupt/vector handling contains special cases for VF, loopback, and VF control VSIs. Incorrect IRQ ownership could double-free MSI-X vectors or fail to release them. The control-VSI sharing logic depends on `ice_get_vf_ctrl_vsi()` and valid pre-existing q-vector state.

Queue-pair enable/disable assumes matching Tx/Rx queue indexes and only checks against `num_rxq` and `num_txq`. XDP ring accesses depend on `vsi->xdp_rings` being sized consistently with Rx queues.

Hardware state polling uses bounded retries; timeout handling is essential because queue enable bits may not transition during reset or firmware trouble. `ice_qp_dis()` intentionally does not wait on Rx disable, so later code must tolerate asynchronous completion.

## Test/Build Signals

Useful build signals are compile coverage of `drivers/net/ethernet/intel/ice/` with XDP, AF_XDP, DCB, SR-IOV, and PTP/Tx-time options enabled because this file has conditional and feature-specific paths through those areas.

Runtime signals include successful VSI open/close, reset rebuild, VF VSI creation, AF_XDP pool attach/detach, XDP enable/disable, queue-pair restart, and ethtool channel changes. Hardware logs should show successful Rx context writes, Tx queue add/disable operations, and no leaked or duplicated MSI-X vectors.

Failure-path testing should inject allocation failures in q-vector, page-pool, XDP Rx queue, Tx timestamp ring, and firmware Tx queue add paths. Important observable results are clean unwinds, no stale queue bitmap bits, no remaining scheduler TEIDs after failed Tx setup, and consistent netdev carrier/subqueue state after `ice_qp_dis()` and `ice_qp_ena()`.
