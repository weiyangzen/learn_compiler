# Research: sources/linux/drivers/acpi/pptt.c

## Purpose
Parses the ACPI Processor Properties Topology Table (PPTT) to provide CPU topology and cache metadata that can override or supplement hardware-probed cacheinfo and CPU hierarchy.

## Important APIs/Data Structures
The file works directly with `struct acpi_pptt_processor`, `struct acpi_pptt_cache`, and `struct acpi_pptt_cache_v1`. Exported queries include `acpi_get_cache_info()`, `cache_setup_acpi()`, `acpi_pptt_cpu_is_thread()`, `find_acpi_cpu_topology()`, `find_acpi_cpu_topology_package()`, `find_acpi_cpu_topology_cluster()`, `find_acpi_cpu_topology_hetero_id()`, `acpi_pptt_get_cpus_from_container()`, `find_acpi_cache_level_from_id()`, and `acpi_pptt_get_cpumask_from_cache_id()`.

## Control Flow
The file lazily caches the PPTT table in `acpi_get_pptt()`. Query functions typically resolve a Linux CPU to an ACPI UID, locate the leaf processor node with `acpi_find_processor_node()`, then walk parent or cache-resource chains to count levels, find topology tags, or update `struct cacheinfo`. Cache setup is incremental: `cache_setup_acpi_cpu()` iterates existing cache leaves, finds matching PPTT cache nodes by type/level, and overwrites only properties marked valid in firmware.

## Dependencies
Depends on ACPI table access, `acpi_get_cpu_uid()`, Linux cacheinfo data structures, and CPU hotplug paths that may call into PPTT repeatedly. The file intentionally avoids the generic ACPI subtable parser because PPTT uses relative references throughout.

## Integration Points
Feeds topology grouping and cache metadata to scheduler/topology/cacheinfo consumers elsewhere in the kernel. It also supports reverse lookups from PPTT containers or cache IDs back to CPU masks.

## Risks
PPTT is reference-heavy and firmware quality-sensitive; malformed lengths, duplicate cache descriptions, missing nodes, or unsupported revisions can lead to partial topology information. The implementation tolerates absence by returning `-ENOENT` and warning once, so some systems will silently fall back to less accurate topology.

## Test/Build Signals
Useful runtime signals are one-time warnings like `No PPTT table found` or `unable to locate core`, plus observed cacheinfo/topology output matching firmware expectations. There is no init hook; behavior is demand-driven by exported queries.
