# Research: sources/linux/arch/x86/mm/numa.c

## Purpose
This file provides the common x86 NUMA bootstrap and CPU/node bookkeeping shared by 32-bit and 64-bit builds. It parses the early `numa=` command line, selects an initialization backend, registers online nodes from memblock NUMA data, and maintains the CPU-to-node and node-to-cpumask mappings used after boot.

## Important APIs/data structures
- `numa_setup()` parses `numa=off`, `numa=fake=`, `numa=noacpi`, and `numa=nohmat`.
- `x86_numa_init()` tries ACPI NUMA, AMD NUMA, Open Firmware NUMA, then falls back to `dummy_numa_init()`.
- `numa_init()` resets APIC-to-node mappings, calls `numa_memblks_init()`, registers nodes, sanitizes CPU mappings, and fills missing CPU mappings round-robin.
- `setup_node_to_cpumask_map()`, `numa_add_cpu()`, `numa_remove_cpu()`, and `cpumask_of_node()` manage per-node CPU masks.
- Global state includes `numa_off`, `__apicid_to_node[]`, `node_to_cpumask_map[]`, `numa_phys_nodes_parsed`, and the early per-CPU `x86_cpu_to_node_map`.

## Control flow
- Early boot enters through the `early_param("numa", numa_setup)` hook.
- `x86_numa_init()` selects the first successful topology source unless NUMA is disabled.
- `numa_init()` clears stale APIC mappings, imports NUMA memblocks, registers nodes via `numa_register_nodes()`, then repairs CPU mappings for missing or offline nodes.
- `dummy_numa_init()` is the non-failing fallback: it creates node 0 and covers all RAM with one memblock.
- Later boot calls like `init_cpu_to_node()` and `init_gi_nodes()` finalize CPU/node visibility before scheduler and zonelist consumers rely on it.

## Dependencies
- Relies on generic NUMA/memblock helpers such as `numa_memblks_init()`, `get_pfn_range_for_nid()`, `alloc_node_data()`, and `memblock_validate_numa_coverage()`.
- Uses arch topology data from `x86_cpu_to_apicid`, `set_apicid_to_node()`, and `early_cpu_to_node()`.
- Depends on boot-time node masks and cpumask allocators from core mm/topology code.

## Integration points
- `srat.c` supplies ACPI-derived APIC-to-node mappings consumed here.
- AMD and OF NUMA backends plug into `x86_numa_init()` through the callback model used by `numa_init()`.
- Scheduler, topology, and memory policy code consume `cpu_to_node`, `cpumask_of_node()`, and online node registration done here.

## Risks
- Incorrect early APIC or memblock NUMA data can silently collapse into the dummy single-node fallback, hiding firmware issues.
- The round-robin `numa_init_array()` fallback is intentionally synthetic; it keeps the system bootable but can misrepresent locality.
- Debug and non-debug `cpu_to_node` paths differ, so misuse before per-CPU setup can be noisy or fragile.

## Test/build signals
- Built as part of x86 MM core code; there are no local selftests in this file.
- Boot log messages such as `NUMA turned off`, `No NUMA configuration found`, and memblock dumps are the main operational signals.
- Success is indirectly visible through correct node registration, CPU masks, and absence of NUMA coverage validation failures.
