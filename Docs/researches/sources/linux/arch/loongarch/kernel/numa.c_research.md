# Research: sources/linux/arch/loongarch/kernel/numa.c

## Purpose
Initializes NUMA topology and memory accounting for LoongArch, including early CPU-to-node mappings, per-CPU area placement, node memory discovery, and PCI bus to node lookup.

## Important APIs/data structures
- `__cpuid_to_node`, `cpus_on_node`, and `phys_cpus_on_node` track logical and physical CPU membership per node.
- `setup_per_cpu_areas()` configures the first percpu chunk and fills `__per_cpu_offset`.
- `init_numa_memory()` is the main memory/topology initialization entry point.
- `early_numa_add_cpu()`, `numa_add_cpu()`, and `numa_remove_cpu()` maintain CPU masks across boot and hotplug.

## Control flow
- Early boot initializes all CPU-to-node mappings to `NUMA_NO_NODE`.
- Per-CPU allocator setup chooses embedded or page-based first-chunk strategies based on node count and allocator availability.
- NUMA memory setup either parses ACPI SRAT/SLIT via `numa_memblks_init(acpi_numa_init, false)` or falls back to a single fake node spanning all DRAM.
- After memblock coverage validation, each possible node gets `alloc_node_data()`, is marked online, and global PFN/node count state is updated.
- CPU hotplug updates node CPU masks through `numa_add_cpu()` and `numa_remove_cpu()`.

## Dependencies
- Generic NUMA memblock infrastructure, ACPI NUMA parsing, memblock APIs, and LoongArch node address translation helpers.
- `setup.c` calls `init_numa_memory()`, while `smp.c` relies on early and runtime CPU-to-node helpers.

## Integration points
- Exports `cpus_on_node`, `__cpuid_to_node`, `__per_cpu_offset`, and `pcibus_to_node()` for the rest of the kernel.
- Bridges early physical CPU IDs from firmware/ACPI to logical CPUs used by SMP and scheduler code.

## Risks
- Early logical/physical CPU numbering must match firmware topology; mistakes skew both locality and hotplug behavior.
- The fake-NUMA fallback is intentionally coarse and may hide topology issues on non-ACPI systems.
- Memblock NUMA coverage validation is a hard gate; partial firmware tables can abort initialization.

## Test/build signals
- Boot logs print node address offsets and PFN ranges, giving direct visibility into discovered topology.
- Successful percpu allocation and sane `numactl`/scheduler locality behavior are practical runtime signals.
