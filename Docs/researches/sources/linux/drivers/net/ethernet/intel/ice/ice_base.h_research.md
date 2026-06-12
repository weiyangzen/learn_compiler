# Research: sources/linux/drivers/net/ethernet/intel/ice/ice_base.h

## Purpose

`ice_base.h` exposes the queue and interrupt base-layer API implemented by `ice_base.c`. It is a compact interface for VSI queue allocation, Rx/Tx queue configuration, interrupt mapping/throttling, single queue-pair enable/disable, Tx queue metadata preparation, and Tx timestamp descriptor count calculation.

The header acts as the boundary between higher-level ICE VSI/netdev lifecycle code and the lower-level queue programming routines. It deliberately does not define data structures of its own; it relies on `ice.h` for core driver types.

## Important APIs/Data Structures

- `ice_vsi_cfg_single_rxq()` and `ice_vsi_cfg_rxqs()` configure one or all Rx queues for a VSI.
- `__ice_vsi_get_qs()` assigns PF-global queue IDs to a VSI using `struct ice_qs_cfg`.
- `ice_vsi_ctrl_one_rx_ring()` and `ice_vsi_wait_one_rx_ring()` start, stop, or wait for one Rx queue.
- `ice_vsi_alloc_q_vectors()`, `ice_vsi_map_rings_to_vectors()`, and `ice_vsi_free_q_vectors()` manage interrupt vector objects and ring-to-vector mapping.
- `ice_vsi_cfg_single_txq()`, `ice_vsi_cfg_lan_txqs()`, and `ice_vsi_cfg_xdp_txqs()` configure Tx queues for LAN traffic and XDP traffic.
- `ice_cfg_itr()`, `ice_cfg_txq_interrupt()`, `ice_cfg_rxq_interrupt()`, and `ice_trigger_sw_intr()` expose interrupt throttle and queue cause programming.
- `ice_vsi_stop_tx_ring()` disables a single Tx ring through firmware scheduler state.
- `ice_fill_txq_meta()` fills `struct ice_txq_meta` from a ring before disabling it.
- `ice_qp_ena()` and `ice_qp_dis()` enable or disable one queue pair.
- `ice_calc_ts_ring_count()` computes the backing descriptor count for Tx timestamp support.

The visible data types are all defined elsewhere, primarily `struct ice_vsi`, `struct ice_hw`, `struct ice_q_vector`, `struct ice_tx_ring`, `struct ice_qs_cfg`, and `struct ice_txq_meta`.

## Control Flow

Higher-level code normally obtains queues with `__ice_vsi_get_qs()`, allocates vectors with `ice_vsi_alloc_q_vectors()`, maps rings using `ice_vsi_map_rings_to_vectors()`, configures Tx queues through `ice_vsi_cfg_lan_txqs()` or `ice_vsi_cfg_xdp_txqs()`, configures Rx queues through `ice_vsi_cfg_rxqs()`, and then programs interrupt causes with the `ice_cfg_*interrupt()` helpers.

Partial runtime changes use the single-queue functions. A queue pair can be stopped with `ice_qp_dis()`, which relies on `ice_fill_txq_meta()` and `ice_vsi_stop_tx_ring()`, and later restarted with `ice_qp_ena()`, which reuses the single Rx/Tx queue configuration helpers.

The header also supports lower-level callers that need direct Rx queue state changes. `ice_vsi_ctrl_one_rx_ring()` can request enable or disable and optionally wait, while `ice_vsi_wait_one_rx_ring()` only verifies the hardware state transition.

## Dependencies

The only direct include is `ice.h`, which supplies the driver-wide types, enum declarations, register abstractions, and common state needed by these prototypes. The API also depends semantically on `ice_common.h` because the implementation calls common-layer queue context and firmware scheduler helpers, but that dependency is intentionally hidden from the header.

Linux kernel networking types appear through `ice.h` rather than directly here. This keeps the header small and avoids duplicating includes for NAPI, netdev, XDP, or Admin Queue structures.

## Integration Points

This header is consumed by ICE driver modules that need queue lifecycle control without reaching into `ice_base.c` internals. Its APIs integrate with VSI setup/rebuild code, reset recovery, interrupt initialization, XDP/AF_XDP setup, netdev queue operations, and SR-IOV/VF handling.

The interface separates driver lifecycle orchestration from queue hardware programming. Callers pass already-created `struct ice_vsi`, `struct ice_hw`, and ring objects, while `ice_base.c` handles the hardware register and firmware command details.

## Risks

The header exposes several low-level operations that require correct sequencing by callers. For example, Tx queue configuration assumes queue IDs, ring DMA, VSI context, and scheduler state are initialized. Rx queue enable/disable assumes the queue context has already been programmed.

`__ice_vsi_get_qs()` is prefixed as an internal-style helper but is exported through this header. Callers must pass a fully initialized `struct ice_qs_cfg` with valid bitmap, map, mutex, and count fields or queue allocation state can be corrupted.

The single queue-pair APIs assume that Tx, Rx, and optional XDP rings are indexed consistently. Callers must not use them for partially initialized or mismatched VSI ring arrays.

## Test/Build Signals

Compile coverage should ensure all prototypes match `ice_base.c` definitions and all consumers include this header rather than declaring local externs. Warnings around incomplete types or mismatched enum signatures would indicate drift from `ice.h` or the implementation.

Runtime validation should exercise full VSI start/stop, reset rebuild, queue-pair restart, XDP queue setup, and interrupt reconfiguration. Header-level integration is healthy when callers can use these APIs without needing private helpers from `ice_base.c`.
