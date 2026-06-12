# Research: sources/linux/net/core/gro_cells.c

## Purpose
`gro_cells.c` provides per-CPU GRO cells for devices that need to queue received skbs into NAPI-backed GRO processing without using a hardware driver's normal NAPI instance. It is a small buffering and scheduling layer around per-CPU skb queues.

## Important APIs/Data Structures
The internal `struct gro_cell` contains an skb queue, a `struct napi_struct`, and a local bottom-half lock. Exported APIs are `gro_cells_receive()`, `gro_cells_init()`, and `gro_cells_destroy()`. The public `struct gro_cells` contains the per-CPU `cells` pointer managed here.

`struct percpu_free_defer` is an internal RCU callback wrapper used to defer freeing the per-CPU cells after NAPI removal.

## Control Flow
`gro_cells_init()` allocates one `struct gro_cell` per possible CPU, initializes each skb queue and local lock, marks the NAPI instance as no-busy-poll, adds NAPI to the device with `gro_cell_poll()`, and enables it.

`gro_cells_receive()` runs under RCU. It drops packets if the device is not up, bypasses cells and calls `netif_rx()` when cells are unavailable, the skb is cloned, or GRO should be elided, and otherwise locks the current CPU cell. If the cell queue exceeds `net_hotdata.max_backlog`, it drops and accounts the skb. Otherwise it appends the skb and schedules NAPI when the queue transitions from empty to non-empty.

`gro_cell_poll()` drains up to the NAPI budget, dequeues under the local lock, and feeds each skb to `napi_gro_receive()`. It completes NAPI when fewer than budget packets were processed. `gro_cells_destroy()` disables and deletes each NAPI instance, purges queued skbs, then frees the per-CPU allocation after an RCU grace period or an expedited grace period fallback.

## Dependencies
The file depends on skb queues, NAPI, netdevice flags, per-CPU allocation, local locks, RCU, `netif_rx()`, `napi_gro_receive()`, and `net_hotdata.max_backlog`. It uses device core drop accounting through `dev_core_stats_rx_dropped_inc()`.

## Integration Points
Virtual devices and tunnel-like receive paths can use GRO cells to batch packets through GRO while preserving per-CPU locality. The NAPI instances are attached to the target `net_device`, so netpoll and device teardown must observe them safely. The implementation bridges non-driver receive paths to the main GRO engine in `gro.c`.

## Risks
Queueing uses per-CPU state selected by `this_cpu_ptr()`, so lock and bottom-half context assumptions matter. Cloned skbs bypass GRO cells, which avoids unsafe aggregation but changes receive path behavior. Destroy must not free per-CPU cells until RCU readers and netpoll can no longer observe the NAPI list. Backlog comparison uses `>` rather than `>=`, so the queue may temporarily reach one over the configured max before dropping.

## Test/Build Signals
Exported symbols provide build coverage for devices using GRO cells. Runtime validation should include init/destroy cycles, receive while device is down, cloned skb bypass, backlog drop accounting, NAPI scheduling on first enqueue, budget-limited polling, and teardown while netpoll or RCU readers may inspect device NAPI lists.
