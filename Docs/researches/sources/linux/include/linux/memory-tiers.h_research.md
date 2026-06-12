# Research: sources/linux/include/linux/memory-tiers.h

## Purpose
Declares NUMA memory-tier abstractions and demotion helpers. It groups memory device types by abstract distance and supports promotion/demotion decisions across heterogeneous memory.

## Important APIs/Data Structures
- `MEMTIER_CHUNK_BITS`, `MEMTIER_CHUNK_SIZE`, and `MEMTIER_ADISTANCE_DRAM` define abstract-distance bucketing.
- `struct memory_dev_type` tracks tier/list linkage, abstract distance, node mask, and kref.
- NUMA APIs allocate/put memory types, initialize/clear node types, register adistance algorithms, convert performance coordinates, and manage temporary memory-type lists.
- NUMA migration APIs expose `next_demotion_node()`, `node_get_allowed_targets()`, and `node_is_toptier()`.
- Non-NUMA or non-migration configs provide safe stubs.

## Control Flow
Memory-device code assigns nodes to memory types with abstract distance values. Tier logic calculates demotion targets and top-tier status for reclaim/migration. Notifier algorithms can influence distance calculation. Without NUMA, calls collapse to no-op or failure defaults.

## Dependencies
Includes types, nodemasks, krefs, mmzone, and notifier support. Performance coordinate handling depends on `struct access_coordinate`.

## Integration Points
Integrates memory hotplug, HMAT/performance data, NUMA balancing, demotion reclaim, and memory-tier sysfs/policy behavior.

## Risks
Abstract-distance values determine tier grouping; wrong values can demote to slower or inappropriate nodes. Kref lifetime of `memory_dev_type` must match node assignment. Stubs returning success for notifier registration on non-NUMA builds can mask feature absence.

## Test/Build Signals
Build signals include NUMA and NUMA migration config matrices. Runtime validation should cover tier creation, DRAM default performance, demotion target selection with allowed masks, node hotplug updates, and non-NUMA stub behavior.
