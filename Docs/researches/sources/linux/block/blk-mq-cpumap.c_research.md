# Research: sources/linux/block/blk-mq-cpumap.c

## Purpose
This file provides helper routines that map CPUs to blk-mq hardware queues. It exists so multiqueue drivers can size and place queue mappings based on CPU topology or device interrupt affinity.

## Important APIs/Data Structures
The exported helpers are `blk_mq_num_possible_queues()`, `blk_mq_num_online_queues()`, `blk_mq_map_queues()`, and `blk_mq_map_hw_queues()`. The main data structure is `struct blk_mq_queue_map`, whose `nr_queues`, `queue_offset`, and per-CPU `mq_map[]` array are populated by these routines. `blk_mq_hw_queue_to_node()` performs the reverse lookup used at queue setup time.

## Control Flow
Queue-count helpers just clamp the number of possible or online CPUs by `max_queues` unless `max_queues` is zero. `blk_mq_map_queues()` asks `group_cpus_evenly()` to partition possible CPUs across the configured queue count and falls back to mapping every CPU to `queue_offset` if that grouping fails. `blk_mq_map_hw_queues()` prefers a bus-provided `irq_get_affinity()` callback so each queue inherits the interrupt affinity mask chosen by the device or bus layer; if any affinity lookup is unavailable, it falls back to the even-grouping logic.

## Dependencies
The code depends on CPU masks, NUMA helpers, the generic CPU-grouping helper, and optional `struct bus_type::irq_get_affinity`. It assumes the caller provides a correctly sized `mq_map` array covering all possible CPUs.

## Integration Points
These helpers are used during blk-mq tag-set and hardware-queue initialization, typically by block drivers and transport layers that need a default CPU-to-queue placement. The resulting mapping influences where software contexts submit work and how per-hctx data structures are allocated on NUMA nodes.

## Risks
The algorithms are intentionally simple and make no attempt to rebalance dynamically after setup, so stale or poor affinity information can lock in a suboptimal mapping. The reverse NUMA lookup in `blk_mq_hw_queue_to_node()` is linear over possible CPUs, which is acceptable at init time but would not scale as a hot-path primitive.

## Test/Build Signals
Build signals are clean export of the mapping helpers and successful compilation against CPU-topology and bus APIs. Runtime signals include expected `mq_map` contents for systems with and without `irq_get_affinity()`, sensible queue counts derived from possible or online CPUs, and NUMA-local hardware context placement during queue initialization.
