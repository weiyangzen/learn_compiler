# Research: sources/linux/include/linux/sched/topology.h

## Purpose
Declares scheduler-domain topology flags, domain structures, topology levels, partitioning APIs, CPU capacity/resource queries, and architecture scaling hooks.

## Important APIs/Data Structures
Generates `SD_*` flag indexes and masks from `sd_flags.h`; defines `struct sd_flag_debug`, `sched_domain_attr`, `sched_domain_shared`, `sched_domain`, `sd_data`, and `sched_domain_topology_level`. Important APIs include `cpu_smt_flags()`, topology mask helpers, `arch_asym_cpu_priority()`, `sched_domain_span()`, `partition_sched_domains()`, `alloc_sched_domains()`, `free_sched_domains()`, `cpus_equal_capacity()`, `cpus_share_cache()`, `cpus_share_resources()`, `set_sched_topology()`, `sched_update_asym_prefer_cpu()`, `rebuild_sched_domains_energy()`, `arch_scale_cpu_capacity()`, `arch_scale_hw_pressure()`, `arch_update_hw_pressure()`, `arch_scale_freq_ref()`, and `task_node()`.

## Control Flow
The header includes `sd_flags.h` twice with different `SD_FLAG` definitions to generate enums. Scheduler domains form parent/child hierarchies with groups, balancing intervals, flags, stats, and a span cpumask stored after the structure body. Topology levels provide mask and flag callbacks used to build domains and rebuild them when partitions or energy models change.

## Dependencies
Includes topology and idle scheduler headers. Depends on cpumasks, RCU, per-CPU domain data, scheduler stats, SMT/cluster/MC configs, energy model plus schedutil, and architecture capacity hooks.

## Integration Points
Used by scheduler domain construction, CPU hotplug, cpusets, NUMA balancing, asymmetric CPU capacity, energy-aware scheduling, and topology diagnostics.

## Risks
`sched_domain_span()` relies on allocation layout rather than a C flexible array due to initialization hazards. Incorrect flags or masks can cause bad load balancing, missed cache sharing, or wrong asymmetric capacity behavior.

## Test/Build Signals
Build across SMT/cluster/MC/NUMA/energy configs. Runtime signals include sched-domain debug dumps, CPU hotplug rebuilds, cpuset partition tests, cache-sharing queries, and asymmetric capacity placement tests.
