# Research: sources/linux/drivers/net/ethernet/qualcomm/rmnet/rmnet_config.h

## Purpose
This header defines the main RMNET configuration data structures and exported helper prototypes shared across RMNET config, virtual-device, handler, and MAP code.

## Important APIs/Data Structures
- `RMNET_MAX_LOGICAL_EP` defines the maximum mux endpoint slots.
- `struct rmnet_endpoint` maps a mux ID to an egress virtual netdev and RCU hlist node.
- `struct rmnet_egress_agg_params` stores aggregation byte/count/time limits.
- `struct rmnet_port` represents one real device associated with RMNET, including data format, mode, endpoint hash heads, bridge endpoint, aggregation state, timer, and work item.
- `struct rmnet_priv`, `struct rmnet_pcpu_stats`, `struct rmnet_vnd_stats`, and `struct rmnet_priv_stats` define per-VND private state and stats.
- Prototypes expose port/endpoint lookup and bridge add/delete helpers, plus `rmnet_link_ops`.

## Control Flow
The header has no executable flow. It provides the state layout that `rmnet_config.c` mutates under RTNL/RCU and that data-path files use during RX/TX handling.

## Dependencies
It includes skb, time, and GRO cells headers. It relies on netdevice, hlist, RCU, spinlock, hrtimer, and workqueue types available through included kernel headers.

## Integration Points
`rmnet_config.c` owns rtnl creation/deletion of `rmnet_port` and endpoints. `rmnet_handlers.c`, `rmnet_vnd.c`, and MAP files use these structures to route muxed packets, account stats, and aggregate egress traffic.

## Risks
`muxed_ep` is an array of 255 hlist heads, so mux IDs must be validated before indexing. Aggregation fields need locking via `agg_lock` and coordinated timer/work cancellation in implementation files. Per-CPU stats require proper `u64_stats_sync` use on readers and writers.

## Test/Build Signals
Compile-time validation comes from all RMNET objects sharing this header. Runtime signals include correct mux endpoint lookup, stable stats reporting, and no RCU/list corruption during add/delete and real-device unregister.
