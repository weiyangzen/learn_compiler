# Research: sources/linux/drivers/base/arch_numa.c

## Purpose
Provides the generic architecture-independent NUMA initialization and CPU/node mapping implementation used by architectures such as arm64 and RISC-V.

## Important APIs/data structures
- `cpu_to_node_map[]` and exported `node_to_cpumask_map[]`: foundational CPU-to-node and node-to-CPU mappings.
- Boot/early init helpers: `numa_parse_early_param()`, `early_map_cpu_to_node()`, `setup_node_to_cpumask_map()`, `setup_per_cpu_areas()`, `numa_register_nodes()`, and `arch_numa_init()`.
- Runtime helpers: `numa_add_cpu()`, `numa_remove_cpu()`, `numa_clear_node()`, `numa_store_cpu_info()`.
- Fallback and optional paths: `dummy_numa_init()`, ACPI NUMA init wrapper, and NUMA emulation helpers.

## Control flow
- Early boot parses the `numa=` kernel parameter, supporting both `off` and emulation forms.
- `arch_numa_init()` chooses an initialization source: ACPI SRAT when ACPI is enabled, OF NUMA when ACPI is disabled, or a single fake node fallback if NUMA is absent/disabled/fails.
- `numa_init()` clears topology state, delegates memory-block discovery to `numa_memblks_init()`, registers online nodes, and allocates node cpumasks.
- Optional per-CPU-area setup uses NUMA distance callbacks to choose percpu layout.

## Dependencies
- ACPI, OF, memblock, numa_memblks, percpu allocator support, and architecture hooks.
- Controlled by `CONFIG_GENERIC_ARCH_NUMA` and various feature symbols such as `CONFIG_HAVE_SETUP_PER_CPU_AREA`, `CONFIG_ACPI_NUMA`, and `CONFIG_NUMA_EMU`.

## Integration points
- Supplies generic NUMA services consumed by scheduler, memory hotplug, percpu allocation, and topology code elsewhere in the kernel.
- Exports `node_to_cpumask_map` and sometimes `cpumask_of_node()`/`__per_cpu_offset`.

## Risks
- Initialization is early-boot critical; bad NUMA tables or partial memblock information can force fallback behavior that changes scheduler and allocator behavior system-wide.
- Emulation and fallback paths intentionally rewrite CPU/node assumptions, so downstream code must tolerate synthetic topologies.
- CPU hotplug correctness depends on consistent maintenance of cpumask mappings.

## Test/build signals
- Boot log messages clearly distinguish real NUMA discovery, disabled NUMA, and fake single-node fallback.
- `CONFIG_GENERIC_ARCH_NUMA` in the Makefile is the compilation gate.
- Exported symbols and early-param registration are strong signals that this file participates in system bring-up, not late runtime only.
