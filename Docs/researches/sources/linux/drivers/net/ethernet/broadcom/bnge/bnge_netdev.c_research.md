# Research: sources/linux/drivers/net/ethernet/broadcom/bnge/bnge_netdev.c

## Purpose
`bnge_netdev.c` implements the Linux netdevice-facing core for BNGE. It allocates/registers the netdev, manages open/close, software and DMA ring allocation, NAPI and MSI-X setup, firmware ring/VNIC/filter setup, RX buffer/page-pool provisioning, stats collection, service-task handling, TPA configuration, queue stats, and netdev feature initialization.

## Important APIs/Data Structures
- Netdev entry points are `bnge_open()`, `bnge_close()`, `bnge_get_stats64()`, `bnge_start_xmit`, and `bnge_features_check` through `bnge_netdev_ops`.
- `bnge_netdev_alloc()` and `bnge_netdev_free()` create/destroy the `struct net_device`, workqueue, timer, stats memory, ethtool ops, MAC address, feature flags, and registration.
- Core allocation uses `bnge_alloc_core()` and `bnge_free_core()` to allocate `bnapi`, RX/TX rings, NQ/CP tree, stats, VNIC attributes, page pools, and ring DMA memory.
- Open path helpers include `bnge_reserve_rings()`, `bnge_request_irq()`, `bnge_init_nic()`, `bnge_init_chip()`, `bnge_enable_napi()`, `bnge_enable_int()`, and `bnge_tx_enable()`.
- Data structures from `bnge_netdev.h` are manipulated heavily: `bnge_net`, `bnge_napi`, `bnge_nq_ring_info`, `bnge_cp_ring_info`, `bnge_rx_ring_info`, `bnge_tx_ring_info`, `bnge_vnic_info`, and `bnge_l2_filter`.

## Control Flow
Allocation registers a netdev with features and initializes link, ring sizing, L2 filter hash, TPA flags, stats memory, workqueue, and timer. Open reserves firmware resources, allocates all software/DMA rings and page pools, adds NAPI, requests IRQs, initializes RX/TX descriptors and ring groups, allocates firmware stats/rings/VNIC/RSS/filter resources, enables NAPI and interrupts, updates PHY settings, wakes TX queues, starts the timer, and polls module status. Service-task flow handles periodic stats, PHY retry, and link async events under the netdev lock. Close disables TX, clears open state, deletes the timer, frees firmware resources, disables NAPI, saves stats, frees RX/TX buffers, releases IRQs, removes NAPI, and frees software core allocations before shutting down link.

## Dependencies
- Depends on `bnge.h` for device state, flags, PCI resources, firmware caps, and helper macros.
- Uses `bnge_hwrm_lib.h` for firmware resources, rings, VNICs, stats, filters, TPA, and link operations.
- Uses `bnge_rmem.h` for ring DMA memory allocation and `bnge_resc.h` indirectly through ring reservation.
- Depends on `bnge_txrx.h` for NAPI poll, TX start, and feature checking.
- Uses Linux netdev, NAPI, queue stats, page pool, DMA, MSI-X IRQ, workqueue, timer, RCU, and ethtool infrastructure.

## Integration Points
- Probe code outside this subset calls `bnge_netdev_alloc()` after firmware and resource discovery; remove path calls `bnge_netdev_free()`.
- Ring sizing depends on resource decisions from `bnge_resc.c` and descriptor/page constants from `bnge_netdev.h` and `bnge_rmem.h`.
- Firmware setup depends on `bnge_hwrm_lib.c`; link synchronization depends on `bnge_link.c`.
- TX/RX runtime processing in `bnge_txrx.c` consumes the rings, doorbells, buffers, NAPI structures, and descriptor state initialized here.
- Queue stats and base stats integrate with Linux `netdev_stat_ops`.

## Risks
- Open/close has many staged resources; error paths must unwind firmware resources, IRQs, NAPI, DMA rings, page pools, VNIC attributes, and stats in the right order.
- Ring counts depend on shared-channel mode, traffic classes, auxiliary/RoCE reservations, and MSI-X allocation; mismatches can index wrong NAPI or TX ring arrays.
- RX page-pool handling has separate head and aggregate pools depending on unreadable netmem and page size; recycling/freeing through the wrong pool can corrupt RX memory accounting.
- L2 filter reference counting and RCU deletion must stay synchronized with firmware filter allocation/free.
- Stats accumulation uses hardware masks and `u64_stats_sync`; missing masks or disabled stats state can produce wrong counters across close/open cycles.

## Test/Build Signals
- Build must include current kernel netdev APIs such as `netif_napi_add_config_locked()`, `netif_queue_set_napi()`, page-pool netmem helpers, and queue stat ops.
- Runtime validation should include repeated open/close, IRQ affinity setup, traffic across all RX/TX queues, RSS, multicast/unicast filter changes, promiscuous/all-multicast modes, GRO/LRO/TPA, jumbo MTU, and stats before/after close.
- Failure-injection tests should target DMA allocation, IRQ request, HWRM ring/VNIC/filter allocation, and page-pool allocation to verify unwind paths.
- Regression signals include leaked firmware IDs, IRQ sync warnings, NAPI use-after-free, empty RX rings, TX timeouts, wrong queue counts, or stale carrier state.
