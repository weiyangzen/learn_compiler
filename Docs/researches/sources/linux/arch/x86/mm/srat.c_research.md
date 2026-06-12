# Research: sources/linux/arch/x86/mm/srat.c

## Purpose
This file adapts ACPI SRAT proximity-domain information into the x86 NUMA model. It translates x2APIC and legacy LAPIC affinity structures into APIC-to-node mappings and exposes a simple `x86_acpi_numa_init()` entry point.

## Important APIs/data structures
- `acpi_numa_x2apic_affinity_init()` handles `struct acpi_srat_x2apic_cpu_affinity`.
- `acpi_numa_processor_affinity_init()` handles `struct acpi_srat_cpu_affinity`.
- `x86_acpi_numa_init()` wraps generic `acpi_numa_init()` and rejects the result if SRAT ended up disabled.

## Control flow
- ACPI SRAT parsing invokes one of the affinity callbacks for each enabled CPU affinity record.
- Each callback validates record size and enabled flags, derives the proximity domain, maps it to a NUMA node, validates the APIC ID, then updates `set_apicid_to_node()` and the parsed node masks.
- `x86_acpi_numa_init()` runs the generic ACPI NUMA parser and returns `-EINVAL` if SRAT was disabled despite successful parsing.

## Dependencies
- Depends on ACPI SRAT infrastructure, proximity-domain-to-node mapping, APIC validation, and UV system-type handling.
- Uses `numa_nodes_parsed` and `numa_phys_nodes_parsed` exported from the wider x86 NUMA setup.

## Integration points
- `numa.c` calls `x86_acpi_numa_init()` as its first NUMA backend and then consumes the APIC-to-node information recorded here.
- UV-specific APIC-ID composition feeds directly into the same node mapping used by common NUMA code.

## Risks
- Firmware record-length mismatches or invalid APIC IDs trigger partial topology loss.
- Large APIC IDs beyond `MAX_LOCAL_APIC` are skipped rather than fatal, which preserves bootability but can underrepresent topology.

## Test/build signals
- Kernel logs such as `SRAT: PXM ... -> APIC ... -> Node ...` and `Too many proximity domains` are the primary signals.
- There are no dedicated tests in this file; successful NUMA initialization in `numa.c` is the downstream validation.
