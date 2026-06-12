# Research: sources/linux/drivers/net/ethernet/marvell/octeontx2/nic/otx2_common.c

## Purpose

This file is the shared PF/VF NIC support layer for OcteonTX2 RVU Ethernet devices. It handles statistics, MAC/MTU configuration, pause and RSS setup, segmentation formats, IRQ coalescing, RX/TX buffer allocation, transmit scheduler setup, NIX queue configuration, NPA aura/pool setup, resource attach/detach, backpressure, mailbox response handlers, capability discovery, and generic DMA unmapping.

## Important APIs/Data Structures

- Stats APIs include `otx2_update_lmac_stats()`, `otx2_update_rq_stats()`, `otx2_update_sq_stats()`, `otx2_get_dev_stats()`, and `otx2_get_stats64()`.
- Configuration APIs include `otx2_set_mac_address()`, `otx2_hw_set_mtu()`, `otx2_config_pause_frm()`, RSS helpers, segmentation setup, and IRQ coalescing.
- Queue and memory APIs include `otx2_alloc_rbuf()`, `otx2_alloc_buffer()`, `otx2_rq_init()`, `otx2_sq_init()`, `otx2_cq_init()`, `otx2_config_nix_queues()`, `otx2_config_nix()`, and `otx2_config_npa()`.
- NPA setup is split into aura/pool initialization and SQ/RQ aura-pool helpers.
- Resource APIs include `otx2_attach_npa_nix()`, `otx2_detach_resources()`, `otx2_ctx_disable()`, `otx2_nix_config_bp()`, and `otx2_nix_cpt_config_bp()`.
- Mailbox handlers update cached hardware state after AF responses, and weak upward mailbox handlers are generated for optional messages.

## Control Flow

Device setup typically attaches NPA/NIX resources, receives mailbox allocation responses, configures NPA auras/pools, configures NIX queue contexts, initializes RSS/segmentation/scheduler state, and enables queues. Queue initialization uses `pfvf->hw_ops` indirection so OTX2, CN10K, and CN20K can supply silicon-specific SQ, aura, pool, refill, and flush behavior while this file owns common sequencing.

RX memory flow allocates page-pool or page-backed buffers, maps them for DMA, and returns pointers to NPA auras. TX scheduler flow allocates scheduler queues across levels, configures topology and weights, flushes SMQs/SQBs during teardown, and frees scheduler queues. Statistics flow issues mailbox requests or reads cached counters, then folds per-queue values into netdev stats.

Mailbox response handlers store AF-provided LF IDs, queue counts, MSIX offsets, link stats, FEC stats, backpressure IDs, and hardware capabilities. Cleanup reverses the setup by stopping queues, disabling contexts, freeing buffers, detaching resources, and clearing IRQ affinity/state.

## Dependencies

- Depends on the RVU mailbox protocol, NIX/NPA admin queue message structures, netdev APIs, DMA mapping, page pool, workqueues, mutexes, XDP/XSK-aware pool handling, and optional DCB support.
- Uses silicon-specific hooks from `dev_hw_ops`, including CN10K/CN20K implementations.
- Uses AF headers and register definitions made available by the NIC Makefile include path.

## Integration Points

- PF and VF probe/open/stop paths use this file as the common setup and teardown engine.
- ethtool and netdev operations call stats, MAC, MTU, pause, RSS, and feature helpers.
- TC, QoS, DCB, XSK, IPsec, and MACsec features depend on queues, scheduler resources, and capability state initialized here.
- AF mailbox communication is the main integration boundary for resource allocation and hardware programming.

## Risks

- The file coordinates many resource lifetimes; partial initialization failure must unwind NPA pools, NIX queues, scheduler queues, IRQs, and mailbox allocations in the correct order.
- Queue sizing and backpressure thresholds use integer formulas tied to hardware behavior; wrong values can cause CQ overflow, drops, or deadlock.
- Shared `mbox.lock` ordering is critical because many helpers allocate mailbox messages and synchronously wait for AF responses.
- `hw_ops` indirection means a missing silicon-specific callback can break queue setup on only one hardware generation.
- Optional feature interactions, especially DCB/PFC, XSK page pools, CPT backpressure, and TC features, increase the risk of configuration conflicts.

## Test/Build Signals

- Build signal: many symbols are exported for PF/VF and feature objects; unresolved exports or prototype drift will fail the NIC build.
- Runtime signal: device open succeeds, NPA/NIX resources attach, queues pass traffic, RSS distributes flows, stats update, MTU/MAC/pause changes apply, and teardown is clean.
- Failure signal: AF mailbox errors, AQ init failures, DMA mapping failures, TX timeout, SQB flush timeout, page-pool allocation errors, or missing stats are key signals from this file's control paths.
