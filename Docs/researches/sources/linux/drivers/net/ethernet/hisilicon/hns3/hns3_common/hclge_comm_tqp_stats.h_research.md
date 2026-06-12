# Research: sources/linux/drivers/net/ethernet/hisilicon/hns3/hns3_common/hclge_comm_tqp_stats.h

## Purpose
`hclge_comm_tqp_stats.h` defines shared TQP queue-pair stat structures and declares helper APIs for collecting and exposing HNS3 per-queue packet statistics.

## Important APIs/data structures
- `HCLGE_COMM_QUEUE_PAIR_SIZE` defines that each TQP contributes two ethtool counters: one TX and one RX.
- `struct hclge_comm_tqp_stats` stores cached TX and RX packet record counters as 64-bit values, while comments identify the firmware query opcodes as 32-bit sources.
- `struct hclge_comm_tqp` embeds `struct hnae3_queue q`, device pointer, cached stats, global queue index, and allocation flag.
- Prototypes declare helpers for stat value copy, string generation, count calculation, reset, and firmware update.

## Control flow
The header itself has no executable control flow. Its embedding contract drives the implementation: callers store queue pointers as `struct hnae3_queue *`, and the implementation recovers `struct hclge_comm_tqp` with `container_of()` to access global index and stats. Update functions fill `tqp_stats`, and ethtool helper functions read from that cache.

## Dependencies
The header includes Linux types, `linux/etherdevice.h`, and `hnae3.h`. It depends on the common HNAE3 queue structure and on command queue types through the `struct hclge_comm_hw` pointer used by the update prototype.

## Integration points
- `hclge_comm_tqp_stats.c` implements the declared helpers.
- Netdev/ethtool stats paths integrate these helpers through AE operation callbacks.
- Queue allocation code must allocate `struct hclge_comm_tqp` objects and publish their embedded `q` pointers through `hnae3_knic_private_info.tqp`.

## Risks
- The embedded-queue layout is part of the module-local contract; replacing `hnae3_queue` allocation with a standalone object would break stats helpers.
- Counter comments mention 32-bit firmware values while the cache is 64-bit; update semantics must be understood before changing accumulation behavior.
- The header exposes only queue-pair packet counters, so adding more per-TQP stats requires synchronized string/count/value changes.

## Test/build signals
- Compile signals catch prototype and struct layout mismatches between allocation code, stats implementation, and ethtool callbacks.
- Runtime validation comes from ethtool statistic count and string/value alignment, especially after queue count or TQP allocation changes.
