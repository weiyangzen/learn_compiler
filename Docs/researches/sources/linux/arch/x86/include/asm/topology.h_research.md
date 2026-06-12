# Research: sources/linux/arch/x86/include/asm/topology.h

## Purpose
Defines the x86-specific topology contract that sits between low-level CPU discovery, NUMA mappings, and generic scheduler/topology code. It exposes how CPUs, cores, dies, packages, nodes, and hybrid-capacity properties are named and queried after the architecture code populates `cpu_data()` and related per-CPU masks.

## Important APIs/Data Structures
`enum x86_topology_domains` enumerates SMT through package-level domains and is used by helpers such as `topology_get_domain_size()`, `topology_get_domain_shift()`, and `topology_get_logical_id()`. `struct x86_topology_system` stores the computed shift/size tables in `x86_topo_system`, while per-CPU and per-node mappings are surfaced through `x86_cpu_to_node_map`, `node_to_cpumask_map`, `cpu_coregroup_mask()`, `cpu_clustergroup_mask()`, `cpu_primary_thread_mask`, and the many `topology_*` accessor macros over `cpu_data(cpu).topo`.

## Control Flow
This header is mostly declarative, but its inlines show the expected flow: early boot code may use `early_cpu_to_node()` before normal per-CPU areas are ready, NUMA setup calls `setup_node_to_cpumask_map()`, and later scheduler and topology users consume masks, logical IDs, and package/core/thread counts through the exported helpers. On SMP builds it additionally routes capacity and ITMT-related decisions through `sched_set_itmt_*()`, `arch_set_cpu_capacity()`, and `arch_scale_freq_*()` hooks once topology and frequency invariance are known.

## Dependencies
The file depends on `linux/numa.h`, `linux/cpumask.h`, `asm/mpspec.h`, `asm/percpu.h`, and `asm-generic/topology.h`, plus `asm/cpufeature.h` and per-CPU declarations in the scheduler-capacity section. Most accessors assume x86 `cpu_data()` topology fields are already defined elsewhere.

## Integration Points
Generic topology consumers call the macros and inlines here instead of inspecting x86 CPU data directly. NUMA initialization, PCI root-bus placement (`x86_pci_root_bus_node()` / `x86_pci_root_bus_resources()`), SMT sibling/core/die mask setup, and scheduler features such as ITMT and hybrid-capacity scaling all plug into this interface.

## Risks
The header mixes early-boot fallbacks, config-guarded stubs, and live per-CPU state, so misuse at the wrong initialization stage can yield misleading node or package IDs. The API also relies on architecture-populated masks and counters being internally consistent; stale `x86_topology_update` state or mismatched domain shifts would propagate bad scheduling and NUMA decisions broadly.

## Test/Build Signals
Behavior is heavily shaped by `CONFIG_NUMA`, `CONFIG_SMP`, `CONFIG_X86_LOCAL_APIC`, `CONFIG_SCHED_MC_PRIO`, `CONFIG_X86_64`, and `CONFIG_DEBUG_PER_CPU_MAPS`. Build success mainly signals that the required generic topology hooks and x86 per-CPU topology fields exist; runtime validation would come from NUMA CPU-to-node mappings, sibling masks, and scheduler capacity behavior rather than from any self-test in this header.
