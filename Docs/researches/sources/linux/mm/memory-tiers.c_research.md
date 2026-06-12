# Research: sources/linux/mm/memory-tiers.c

## Purpose

`memory-tiers.c` implements the kernel's memory tier registry and NUMA demotion topology. It groups NUMA memory nodes into ordered tiers using abstract distance values, exposes tier devices under the `memory_tiering` virtual bus, calculates demotion targets between lower tiers, and provides helper APIs for memory-device drivers and NUMA balancing/migration code. It also supports abstract-distance algorithms based on registered notifiers and default DRAM performance coordinates.

## Important APIs and Data Structures

- `struct memory_tier` represents one abstract-distance chunk. It links into the global `memory_tiers` list, owns a list of `memory_dev_type` entries, records `adistance_start`, exposes a `struct device`, and caches `lower_tier_mask` for demotion fallback.
- `struct node_memory_type_map node_memory_types[MAX_NUMNODES]` maps each NUMA node to a `memory_dev_type` with a per-node `map_count` so multiple devices on the same node can share one type reference.
- `default_dram_type`, `default_dram_nodes`, and `default_memory_types` provide the fallback type and storage for memory types not owned by a device driver.
- `memory_tier_lock` serializes tier list, node map, memtype node masks, and demotion-target rebuilds. Per-node `pg_data_t->memtier` pointers are published with RCU for lockless readers.
- `alloc_memory_type()`, `put_memory_type()`, `init_node_memory_type()`, `clear_node_memory_type()`, `mt_find_alloc_memory_type()`, and `mt_put_memory_types()` are exported helpers for memory-device type ownership.
- `node_is_toptier()`, `node_get_allowed_targets()`, and `next_demotion_node()` are migration-facing helpers when `CONFIG_NUMA_MIGRATION` is enabled.
- `mt_set_default_dram_perf()`, `mt_perf_to_adistance()`, `register_mt_adistance_algorithm()`, `unregister_mt_adistance_algorithm()`, and `mt_calc_adistance()` provide the abstract-distance calculation interface.
- `memory_tier_init()` registers the virtual bus and core state at `subsys_initcall`; `memory_tier_late_init()` assigns remaining memory nodes at `late_initcall`; `memtier_hotplug_callback()` updates tiers when nodes gain or lose memory.
- The optional `/sys/kernel/mm/numa/demotion_enabled` knob is backed by `numa_demotion_enabled` and resets kswapd hopeless state when demotion is enabled.

## Control Flow

Early setup begins in `memory_tier_init()`. It registers the `memory_tiering` virtual subsystem, allocates `node_demotion` when NUMA migration is compiled in, allocates the default DRAM memory type at `MEMTIER_ADISTANCE_DRAM`, records nodes that have both memory and CPUs in `default_dram_nodes`, and registers a node hotplug notifier.

Drivers may predeclare node memory types with `init_node_memory_type()`. Internally `__init_node_memory_type()` only takes one reference per `(node, memtype)` despite multiple mapped devices, and increments `map_count` for repeated attachments. `clear_node_memory_type()` decrements that count and drops the memtype reference when the final attachment disappears.

Late initialization runs after firmware and memory-device discovery. `memory_tier_late_init()` takes `get_online_mems()` and `memory_tier_lock`, then assigns every `N_MEMORY` node without an explicit type through `set_node_memory_tier()`. That function computes an abstract distance with `mt_calc_adistance()`, falls back to a default memory type if allocation fails, links the node into the memtype's node mask, creates or finds the matching tier through `find_create_memory_tier()`, and RCU-publishes the tier pointer in `NODE_DATA(node)->memtier`.

Tier creation is ordered by abstract-distance chunks. `find_create_memory_tier()` rounds a memtype's distance down to `MEMTIER_CHUNK_SIZE`, searches the sorted `memory_tiers` list, creates a new `struct memory_tier` and device if needed, then links the memtype into the tier's `memory_types` list. `nodelist_show()` derives the tier's sysfs node list by OR-ing all node masks from its memory types.

Removal uses `clear_node_memory_tier()`. It clears the per-node RCU pointer, waits for `synchronize_rcu()`, removes the node from its memtype's node mask, unlinks an empty memtype from the tier, and unregisters an empty tier device. Hotplug events call this on `NODE_REMOVED_LAST_MEMORY` and call `set_node_memory_tier()` on `NODE_ADDED_FIRST_MEMORY`; successful changes rebuild demotion targets.

When NUMA migration is enabled, `establish_demotion_targets()` rebuilds all demotion state under `memory_tier_lock`. It first clears every node's preferred mask and every tier's lower-tier mask, then for each memory node selects the nearest node or nodes in the next lower tier using `find_next_best_node()` and `node_distance()`. It then walks tiers in reverse to identify the highest tier that contains CPU nodes and sets `top_tier_adistance`; finally it walks top-to-bottom to populate each tier's `lower_tier_mask` with all lower memory nodes for fallback allocations.

Demotion readers use RCU. `node_is_toptier()` compares the node's published tier distance against `top_tier_adistance`. `node_get_allowed_targets()` copies the current tier's `lower_tier_mask`. `next_demotion_node()` intersects the node's preferred mask with the caller's allowed mask, picks a random preferred target if possible, and otherwise uses the complement of the allowed mask as a skip mask for `find_next_best_node()`.

Abstract-distance support is notifier based. `register_mt_adistance_algorithm()` and `unregister_mt_adistance_algorithm()` manage a blocking notifier chain; `mt_calc_adistance()` calls the chain and leaves the caller's default value intact if no algorithm stops the chain. `mt_set_default_dram_perf()` records and validates baseline DRAM access coordinates, rejecting mismatched DRAM baselines with a permanent error flag. `mt_perf_to_adistance()` converts another coordinate to an abstract distance by scaling default DRAM distance with latency and bandwidth ratios.

## Dependencies

The file depends on kernel list handling, `struct device` and virtual bus registration, sysfs/kobject support, NUMA node masks and node states, memory hotplug notifiers, `pg_data_t`, RCU pointer publication, mutexes, krefs, blocking notifier chains, slab allocation helpers, memory-tiers public declarations, and NUMA balancing/migration constants. Under `CONFIG_NUMA_MIGRATION`, it also depends on node-distance selection and migration demotion policy. Under `CONFIG_NUMA_BALANCING`, `folio_use_access_time()` depends on `sysctl_numa_balancing_mode` and top-tier classification.

## Integration Points

Memory-device drivers integrate by allocating memory types, initializing a node's type before tier assignment, clearing it when devices go away, and optionally registering abstract-distance algorithms. Firmware or platform code can feed default DRAM performance coordinates through `mt_set_default_dram_perf()` so performance-based algorithms can call `mt_perf_to_adistance()`.

Core MM migration and reclaim integrate through demotion helpers. Reclaim code can ask `next_demotion_node()` for a target, policy code can ask `node_get_allowed_targets()` for lower-tier masks, and NUMA balancing can use `folio_use_access_time()` to repurpose folio `_last_cpupid` for access-time tracking on non-top-tier memory. Sysfs integration exposes tier device `nodelist` attributes and the global NUMA demotion enable switch.

Memory hotplug integrates through `memtier_hotplug_callback()`, which updates node-tier associations when the first memory is added to a node or the last memory is removed. The file also integrates with kswapd state by clearing hopelessness when demotion transitions from disabled to enabled.

## Risks

The main correctness risk is stale or inconsistent tier state. Writers update node maps, tier lists, memtype node masks, demotion masks, and `pg_data_t->memtier` under `memory_tier_lock`, while readers may use RCU without that lock. Missing `synchronize_rcu()` or publishing a tier before its memtype/node masks are coherent can let migration readers observe freed or partially initialized state.

Reference accounting for `memory_dev_type` is subtle because `map_count` is per node but the kref is taken only on the first map of a matching memtype. Incorrect clear ordering can leak a type, drop it while still assigned, or remove a memtype from a tier while another node still contributes to it.

Demotion topology depends on sorted tier ordering and node masks. A wrong abstract-distance chunk, stale `top_tier_adistance`, or incorrect `lower_tier_mask` rebuild can send reclaim to an equal or higher tier, prevent promotion from eligible memory-only tiers, or leave nodes without demotion targets. `next_demotion_node()` intentionally allows concurrent updates, so callers cannot assume the returned node remains online or remains the best target.

Default DRAM performance is global and becomes permanently disabled after a baseline mismatch. That avoids unstable abstract-distance calculations, but it means one inconsistent platform report can force fallback behavior for the rest of the boot.

## Test and Build Signals

Build coverage should include `CONFIG_NUMA_MIGRATION`, `CONFIG_NUMA_BALANCING`, `CONFIG_SYSFS`, memory hotplug, and configurations without migration support where demotion functions compile away. Exported-symbol users should build against `alloc_memory_type`, `put_memory_type`, node type helpers, memory type list helpers, abstract-distance notifier APIs, and distance conversion helpers.

Runtime signals include successful registration of the `memory_tiering` bus, creation and removal of memory tier devices with correct `nodelist` output, no lockdep warnings around `memory_tier_lock` and RCU dereferences, stable node hotplug add/remove cycles, correct kref behavior when multiple devices share one node type, and demotion target logs matching expected node distances. Functional validation should exercise driver-provided memtypes, fallback default DRAM assignment, abstract-distance notifier success and fallback, default DRAM performance mismatch handling, enabling `/sys/kernel/mm/numa/demotion_enabled`, `next_demotion_node()` with restricted allowed masks, and hotplug rebuilds of preferred and fallback demotion masks.
