# Research: sources/linux/drivers/net/ethernet/netronome/nfp/nfp_net_xsk.c

## Purpose
Adds AF_XDP zero-copy support for compatible NFP datapaths. It manages XSK RX buffer stash/free/drop, fills RX freelists from an XSK pool, maps/unmaps XSK pools for DMA, reconfigures queues when a pool is installed or removed, and wakes NAPI for XSK TX work.

## Important APIs/Data Structures
- `nfp_net_xsk_setup_pool()` installs, swaps, or removes an XSK pool on a queue.
- `nfp_net_xsk_rx_ring_fill_freelist()` allocates XDP buffers from the pool and posts DMA addresses to RX descriptors.
- `nfp_net_xsk_rx_unstash()`, `nfp_net_xsk_rx_free()`, `nfp_net_xsk_rx_bufs_free()`, and `nfp_net_xsk_rx_drop()` manage per-descriptor XSK RX buffers and drop stats.
- `nfp_net_xsk_wakeup()` schedules the queue's NAPI instance.

## Control Flow
Pool setup rejects unsupported datapaths and firmware modes, maps the pool for DMA, clones datapath state, swaps `xsk_pools[queue_id]`, and reconfigures rings. On failure it unmaps the newly supplied pool. Freelist fill loops while ring space remains, obtains an XDP buffer, stores the buffer/DMA address, writes a 48-bit DMA descriptor, then publishes all descriptors with a write barrier and queue-controller write-pointer update.

## Dependencies
Uses AF_XDP pool APIs, DMA mapping, XDP trace/drop accounting, NFP datapath cloning/reconfiguration, control BAR RX offset constraints, and queue-controller pointer updates.

## Integration Points
`nfp_net_dp.c` detects installed XSK pools during RX ring allocation/reset/free. NAPI poll implementations call the XSK fill/drop helpers. Netdev XDP setup hooks call `nfp_net_xsk_setup_pool()`, and XSK socket wakeups call `nfp_net_xsk_wakeup()`.

## Risks
The file intentionally rejects NFDK and older firmware layouts to keep hot paths simpler. Queue IDs are trusted from the XSK setup path, so setup validation must precede wakeup use. DMA mapping/unmapping must match pool lifetime, especially on failed ring reconfiguration. Freelist fill relies on the one-empty-slot ring invariant.

## Test/Build Signals
Build signals include AF_XDP API availability and datapath fields. Runtime signals include successful zero-copy socket bind on supported queues, expected `-EOPNOTSUPP` on NFDK/old firmware, RX refill using XSK buffers, drop counters increasing on XSK drops, and NAPI wakeup driving TX/RX progress.
