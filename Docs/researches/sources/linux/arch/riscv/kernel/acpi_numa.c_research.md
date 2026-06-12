# Research: sources/linux/arch/riscv/kernel/acpi_numa.c

## Purpose
Maps ACPI SRAT proximity-domain information onto Linux NUMA node ids for RISC-V CPUs and memory.

## Important APIs/Data Structures
- Callable helpers and entry points include `acpi_numa_get_nid`, `get_cpu_for_acpi_id`, `acpi_parse_rintc_pxm`, `acpi_map_cpus_to_nodes`, `acpi_numa_rintc_affinity_init`.
- Key types or ABI containers include `union acpi_subtable_headers`, `struct acpi_srat_rintc_affinity`, `struct acpi_table_srat`.
- Notable constants or macros include `pr_fmt`.

## Control Flow
`acpi_numa_rintc_affinity_init()` validates SRAT RINTC affinity records and builds the PXM-to-node map, while `acpi_map_cpus_to_nodes()` later walks SRAT entries again, resolves ACPI processor UIDs back to logical CPUs through `acpi_get_cpu_uid()`, and feeds `early_map_cpu_to_node()` for each CPU.

## Dependencies
- Explicit includes: `linux/acpi.h`, `linux/bitmap.h`, `linux/kernel.h`, `linux/mm.h`, `linux/memblock.h`, `linux/mmzone.h`, `linux/module.h`, `linux/topology.h`, `asm/numa.h`.

## Integration Points
Depends on `acpi.c` for CPU UID lookup and on generic ACPI NUMA helpers such as `acpi_map_pxm_to_node()`, `bad_srat()`, and `node_set()`. The result feeds topology and memory-policy setup early in boot.

## Risks
A mismatch between MADT CPU enumeration and SRAT affinity tables quietly drops NUMA information for some CPUs. Invalid SRAT record lengths or too many PXMs force `bad_srat()` and can collapse NUMA topology back to a degraded configuration.

## Test/Build Signals
Built only with `CONFIG_ACPI_NUMA`. Boot-time `pr_info()` lines that print `PXM -> HARTID -> Node` are the clearest success signal.
