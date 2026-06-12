# Research: sources/linux/drivers/acpi/acpi_mrrm.c

## Purpose
This file parses the ACPI Memory Range and Region Mapping (MRRM) table and publishes its memory-range metadata in sysfs. It also exposes the maximum memory-region count to other kernel code.

## Important APIs/Data Structures
`struct mrrm_mem_range_entry` stores base, length, NUMA node, and local/remote region IDs for one parsed range. Global state includes `max_mem_region`, the allocated entry array, and the parsed entry count. Key functions are exported `acpi_mrrm_max_mem_region()`, `acpi_parse_mrrm()`, `get_node_num()`, `add_boot_memory_ranges()`, and `mrrm_init()`.

## Control Flow
`mrrm_init()` runs as a `device_initcall`, asks ACPI core to parse the `MRRM` table, and on success builds `/sys/firmware/acpi/memory_ranges/rangeN/...`. `acpi_parse_mrrm()` validates table revision and flags, counts variable-length memory-range entries, allocates the local array, then copies each firmware entry into the simplified internal representation while resolving a NUMA node by checking which populated zone intersects the range. `add_boot_memory_ranges()` creates one kobject per entry and installs readonly attributes for base, length, node, and region IDs.

## Dependencies
The file depends on ACPI MRRM table definitions, sysfs/kobject support, and NUMA zone metadata for node resolution.

## Integration Points
Userspace sees the parsed data under the ACPI firmware sysfs tree. Other kernel components, explicitly including resctrl per the source comment, can call `acpi_mrrm_max_mem_region()`.

## Risks
The code trusts variable-length entry walking based on firmware-supplied lengths. Unsupported "OS assigns regions" flags cause early rejection. Node resolution is heuristic by zone intersection and can return `-ENOENT`. Partial sysfs creation is cleaned up, but the parsed array itself remains global for system lifetime.

## Test/Build Signals
Build is gated by `CONFIG_ACPI_MRRM`. Runtime validation requires a present MRRM table, successful sysfs creation of `memory_ranges/range*`, correct values for region IDs and NUMA nodes, and sensible `max_mem_region` exposure to in-kernel consumers.
