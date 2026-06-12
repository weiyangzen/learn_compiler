# Research: sources/linux/include/linux/node.h

## Purpose
Declares NUMA node device structures, memory/cache performance attributes, memory hotplug notifier helpers, and registration APIs for node/cpu/memory relationships.

## Important APIs/Data Structures
`access_coordinate` describes read/write bandwidth and latency plus access class. Cache enums describe access coordinate class, indexing, write policy, and mode. `node_cache_attrs` describes cache level, size, line size, associativity, indexing/write policy/mode, and HMEM attributes. `node` wraps a device and optional cache/performance lists. `node_notify` describes hotplug notification payloads. APIs add cache/perf attrs, register memory blocks under nodes, register notifiers, notify node events, initialize/register/unregister nodes, register CPUs under nodes, unregister memory blocks, and register memory nodes under compute nodes. `to_node()` converts device to node.

## Control Flow
NUMA initialization registers node devices, attaches CPUs/memory blocks, optionally reports HMEM/cache attributes, and emits hotplug notifications when first/last memory appears or disappears. Disabled configs provide no-op or success stubs.

## Dependencies
Depends on device model, lists, notifier blocks, memory block declarations, NUMA/hotplug/HMEM configs, and container macros.

## Integration Points
Connects memory hotplug, sysfs node devices, NUMA CPU/memory topology, heterogeneous memory performance reporting, and cache attribute exposure.

## Risks
Config-dependent stubs can hide missing NUMA/hotplug behavior. Hotplug notifier ordering is important for first/last memory transitions. Attribute data must remain valid while exposed through node devices.

## Test/Build Signals
Build with NUMA, memory hotplug, and HMEM reporting combinations. Tests should cover node registration, CPU and memory association, memory hotplug notifications, cache/perf sysfs attributes, and disabled-config stub compilation.
