# Research: sources/linux/kernel/sched/topology.c

## Purpose
`topology.c` builds, validates, attaches, updates, and destroys scheduler domains, scheduler groups, root domains, performance domains, CPU-capacity asymmetry data, and NUMA topology masks. It is the scheduler's main implementation for translating CPU, cache, package, NUMA, cpuset, housekeeping, and energy-model topology into load-balancing domains.

## Important APIs/Data Structures
External APIs include `sched_domains_mutex_lock()`, `sched_domains_mutex_unlock()`, `rebuild_sched_domains_energy()`, `rq_attach_root()`, `sched_get_rd()`, `sched_put_rd()`, `init_defrootdomain()`, `group_balance_cpu()`, `sched_update_asym_prefer_cpu()`, `set_sched_topology()`, NUMA helpers such as `find_numa_distance()`, `sched_init_numa()`, `sched_update_numa()`, `sched_domains_numa_masks_set()`, `sched_domains_numa_masks_clear()`, `sched_numa_find_closest()`, `sched_numa_find_nth_cpu()`, `sched_numa_hop_mask()`, and domain partitioning APIs `alloc_sched_domains()`, `free_sched_domains()`, `sched_init_domains()`, and `partition_sched_domains()`.

Key data structures include `struct root_domain`, `struct sched_domain`, `struct sched_group`, `struct sched_group_capacity`, `struct sched_domain_shared`, `struct sched_domain_topology_level`, `struct perf_domain`, `struct s_data`, `enum s_alloc`, `struct asym_cap_data`, NUMA distance arrays, NUMA mask tables, and current domain partition state `doms_cur`, `ndoms_cur`, and `dattr_cur`.

Important global state includes `sched_domains_mutex`, temporary cpumasks, per-CPU cached domain pointers (`sd_llc`, `sd_numa`, `sd_asym_packing`, `sd_asym_cpucapacity`, and related IDs/shared state), static keys `sched_asym_cpucapacity`, `sched_cluster_active`, and optional `sched_energy_present`, plus the default and overrideable scheduler topology arrays.

## Control Flow
Boot-time setup enters `sched_init_domains()`, allocates temporary masks and fallback domains, lets the architecture update CPU topology, scans asymmetric CPU capacities, creates an initial housekeeping CPU domain partition, and calls `build_sched_domains()`. `build_sched_domains()` allocates per-topology-level domain/group/capacity storage, constructs per-CPU sched-domain chains bottom-up through `sd_init()`, verifies non-NUMA spans with `topology_span_sane()`, builds normal or overlapping NUMA groups, assigns shared LLC state, initializes group capacities, attaches each CPU through `cpu_attach_domain()`, and updates asymmetry/cluster static keys.

`cpu_attach_domain()` removes degenerate domains, transfers shared state where needed, prints debug information when enabled, attaches the runqueue to a root domain with `rq_attach_root()`, publishes the new domain pointer through RCU, marks sched-domain sysctls dirty, destroys old domains after an RCU grace period, and refreshes per-CPU cached top-domain pointers through `update_top_cache_domain()`.

Domain partition updates flow through `partition_sched_domains()`, which holds `sched_domains_mutex`, compares new partitions and attributes with current ones, detaches deleted domains, builds new domains, optionally builds energy-model performance domains, updates EAS static key state, swaps current partition arrays, refreshes debugfs, and rebuilds deadline root-domain accounting.

NUMA setup records unique node distances, optionally records architecture-modified scheduler distances, builds per-hop cpumasks per node, appends NODE/NUMA levels to the topology array, classifies topology as direct, glueless mesh, or backplane, and provides RCU-protected lookup helpers for closest or nth CPUs by NUMA distance. CPU hotplug on first/last CPU of a node resets and rebuilds NUMA topology.

## Dependencies
The file includes scheduler isolation, scheduler clock, binary search, and private `sched.h`. It depends heavily on cpumask APIs, CPU topology masks, node distance APIs, housekeeping masks, CPU hotplug locking by callers, RCU, static keys, root-domain helpers from `sched.h`, deadline and RT root-domain structures, energy model and schedutil readiness when EAS is enabled, proc sysctl when the energy-aware sysctl exists, and architecture hooks such as `arch_update_cpu_topology()` and `arch_sched_node_distance()`.

## Integration Points
Topology code integrates the scheduler with CPU hotplug, cpusets/domain partitioning, NUMA topology, architecture CPU-capacity and package/cache masks, load balancing, deadline bandwidth accounting, RT overload tracking, energy-aware scheduling, scheduler debugfs/sysctl state, and per-CPU fast-path domain caches used by wakeup and load-balance code.

Root domains connect runqueues into isolated scheduling islands, with `rq_attach_root()` updating online/span masks and deadline server root attachments. Scheduler groups and group capacities feed load-balance decisions. The optional performance-domain list attached to each root domain enables energy-aware scheduling when the topology and frequency model satisfy EAS constraints.

## Risks
The code is memory-lifetime and concurrency sensitive. Sched-domain and perf-domain structures are published through RCU and freed later; premature freeing or missing synchronization can corrupt load-balancing readers. Domain/group construction must ensure spans are either disjoint or equal for non-NUMA levels; partial overlap can break circular group lists. NUMA overlapping domains require correct group balance masks, or balancing can select the wrong canonical CPU.

Topology rebuilds interact with CPU hotplug, cpusets, housekeeping isolation, architecture topology changes, and static keys. Incorrect reference counting of root domains, groups, group capacities, or shared LLC state can leak memory or free live structures. Energy-aware scheduling must be disabled when asymmetry, SMT, frequency invariance, cpufreq readiness, or energy-model requirements are not met. NUMA distance validation protects against invalid SLIT or architecture distances; ignoring it can build unusable topology arrays.

## Test/Build Signals
Build coverage should include `CONFIG_SMP`, `CONFIG_NUMA`, `CONFIG_SCHED_SMT`, `CONFIG_SCHED_CLUSTER`, `CONFIG_SCHED_MC`, `CONFIG_ENERGY_MODEL`, `CONFIG_CPU_FREQ_GOV_SCHEDUTIL`, `CONFIG_PROC_SYSCTL`, CPU hotplug, and housekeeping/isolation configurations. Runtime signals include successful boot domain construction, CPU online/offline operations, cpuset partition changes, `sched_verbose` debug output without topology errors, correct `/proc/sys/kernel/sched_energy_aware` behavior when available, EAS enabling only on supported root domains, valid NUMA closest/nth/hop mask queries under RCU, and no WARNs from topology sanity, domain subset, group span, or reference-count checks.
