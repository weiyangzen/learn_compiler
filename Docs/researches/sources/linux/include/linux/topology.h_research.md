# Research: sources/linux/include/linux/topology.h

## Purpose
Provides generic CPU, NUMA, memory-node, and scheduler topology accessors with architecture override points.

## Important APIs/Data Structures
The header defines local/remote distance defaults, reclaim distance, node reclaim tuning, per-CPU NUMA node accessors, memoryless-node accessors, topology ID and cpumask fallback macros, primary-thread detection, NUMA hop iterators, scheduler NUMA helpers, and CPU capacity scale accessors.

## Control Flow
Architecture code may override topology macros. Generic code queries current CPU node, CPU-to-node mappings, nearest memory node, sibling/core/package masks, NUMA hop masks, and per-CPU capacity when scheduling or managing memory.

## Dependencies
The header depends on architecture topology, cpumasks, nodemasks, bitops, mm zones, SMP, percpu data, and `asm/topology.h`.

## Integration Points
Scheduler load balancing, NUMA memory policy, sysfs topology exposure, CPU capacity scaling, node reclaim, and architecture topology discovery use this API.

## Risks
Fallback topology values are conservative and may hide real hardware topology if architecture support is missing. NUMA distance iteration is O(N^2). RCU locking is required for NUMA hop mask iteration.

## Test/Build Signals
Build NUMA and non-NUMA, memoryless-node, and percpu-node configurations. Runtime tests should verify CPU-to-node mappings, sibling masks, primary-thread selection, hop-mask iteration, and capacity scale updates.
