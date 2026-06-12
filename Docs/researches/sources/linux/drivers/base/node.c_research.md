# Research: sources/linux/drivers/base/node.c

## Purpose
This file implements the sysfs-facing NUMA node subsystem. It registers one `node` device per online node, exposes CPU and memory statistics, models node-to-node access and cache topology, and links CPUs and memory blocks beneath the appropriate node devices.

## Important APIs/Data Structures
- `node_subsys`: subsystem named `node`.
- `struct node *node_devices[MAX_NUMNODES]`: global registry of node devices.
- Node notifier APIs: `register_node_notifier()`, `unregister_node_notifier()`, `node_notify()`.
- Topology helpers: `register_node()`, `unregister_node()`, `register_cpu_under_node()`, `unregister_cpu_under_node()`, `register_memory_blocks_under_node_hotplug()`, `unregister_memory_block_under_nodes()`.
- Access-topology support:
  `struct node_access_nodes`, `node_set_perf_attrs()`, `node_update_perf_attrs()`, `register_memory_node_under_compute_node()`.
- Cache-topology support:
  `struct node_cache_info`, `node_add_cache()`.
- Sysfs groups:
  per-node `meminfo`, `numastat`, `distance`, `vmstat`, binary `cpumap` and `cpulist`; root-level node-state masks such as `possible`, `online`, `has_memory`, `has_cpu`.

## Control Flow
- `node_dev_init()` registers the subsystem, creates a device for each online node, and then links existing memory blocks under nodes.
- `register_node()` allocates the node object, registers its device, caches it in `node_devices[]`, hooks hugetlb/compaction/reclaim helpers, links present CPUs, and initializes cache tracking.
- `unregister_node()` performs the inverse teardown: subsystem-specific unregister calls, removal of access and cache child devices, device unregister, and clearing `node_devices[]`.
- Statistics paths are read-mostly:
  `node_read_meminfo()`, `node_read_numastat()`, `node_read_vmstat()`, and `node_read_distance()` synthesize per-node information from MM and NUMA accounting.
- CPU topology links are created by `register_cpu_under_node()` using reciprocal sysfs links between CPU devices and node devices.
- Memory topology links are created for boot memory by `register_memory_blocks_under_nodes()` and for hotplug memory by `register_memory_blocks_under_node_hotplug()`, both ultimately using reciprocal sysfs links.
- Access-class modeling uses `node_init_node_access()` to lazily create `accessN` child devices, then adds `initiators`/`targets` group links and optional heterogeneous memory performance attributes.
- Cache modeling lazily creates a `memory_side_cache` device, then adds per-level `indexN` children with cache attribute groups.

## Dependencies
- MM and NUMA infrastructure: `NODE_DATA()`, node state masks, `node_page_state*()`, `fold_vm_numa_events()`, `node_distance()`.
- Memory hotplug and memblock helpers: `find_memory_block_by_id()`, `memory_block_add_nid_early()`, `walk_memory_blocks()`, `for_each_mem_region()`.
- Driver core and sysfs APIs for device registration, binary attributes, and reciprocal links.
- Optional integration points behind config flags:
  `CONFIG_MEMORY_HOTPLUG`, `CONFIG_HMEM_REPORTING`, `CONFIG_MEMORY_FAILURE`, `CONFIG_HIGHMEM`, `CONFIG_TRANSPARENT_HUGEPAGE`, `CONFIG_UNACCEPTED_MEMORY`.

## Integration Points
- Consumes `memory.c` helpers to attach memory-block devices to nodes and to preserve early-memory NUMA/zone information.
- Updates mempolicy performance data when CPU access coordinates are set or updated.
- Hooks into hugetlb, compaction, and reclaim subsystems on node registration.
- Exposes heterogeneous memory relationships to userspace through `initiators` and `targets` groups.
- Adds optional architecture-specific node attributes through `arch_node_dev_group` when enabled.

## Risks
- Node-to-memory linking assumes hotplugged blocks belong to a single node, while early memory may span multiple nodes or zones and is deliberately marked less manageable.
- Access and cache child devices are dynamically created with multiple sysfs operations; partial failures can leave incomplete topology exposure.
- Statistics output mixes many config-dependent counters, so enum or stat-name churn elsewhere can silently change user-visible content.
- The global `node_devices[]` table is central to lookups; misuse before registration or after teardown would break topology linking quickly.

## Test/Build Signals
- The file builds into the base driver/MM topology layer and is exercised implicitly by NUMA-capable boots.
- Strong runtime signals are present in sysfs:
  `/sys/devices/system/node/`, per-node `meminfo`, `numastat`, `vmstat`, `distance`, `cpumap`, `cpulist`, and node-to-CPU/memory links.
- Feature-specific validation should cover:
  memory hotplug link creation, `CONFIG_HMEM_REPORTING` performance attributes, and `node_add_cache()` output for memory-side cache devices.
