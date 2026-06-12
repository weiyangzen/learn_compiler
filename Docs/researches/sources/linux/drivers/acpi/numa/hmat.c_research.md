# Research: sources/linux/drivers/acpi/numa/hmat.c

## Purpose
`hmat.c` parses the ACPI Heterogeneous Memory Attribute Table and translates firmware-reported initiator/target locality and cache information into Linux memory-tiering, node-performance, and hmem resource registrations.

## Important APIs/Data Structures
The major in-memory models are `struct memory_target`, `struct memory_initiator`, `struct memory_locality`, and `struct target_cache`. They are kept in global lists guarded where necessary by `target_lock`.

Important exported APIs are `hmat_get_extended_linear_cache_size()` and `acpi_get_genport_coordinates()`, both of which expose HMAT-derived information to other subsystems, including the CXL namespace.

Important internal entry points include `hmat_parse_locality()`, `hmat_parse_cache()`, `hmat_parse_proximity_domain()`, `hmat_register_targets()`, `hmat_hotplug_target()`, `hmat_callback()`, and `hmat_init()`.

## Control Flow
Initialization starts in `hmat_init()`. It first refuses to run if SRAT is disabled or HMAT was disabled by boot policy. It then parses SRAT memory-affinity and generic-port-affinity entries to seed the set of potential targets before reading HMAT itself.

After loading the HMAT table, the file validates the revision, parses all supported subtable types, and accumulates:
- memory targets and their address resources
- optional local processor PXM bindings
- locality matrices for latency/bandwidth
- cache descriptors per target

Locality parsing normalizes raw table entries into nanoseconds or MB/s with `hmat_normalize()`, then updates the appropriate access coordinates in `memory_target`.

Registration is a second phase. `hmat_register_targets()` iterates targets and:
- registers hmem resources for eligible memory ranges
- computes best initiator sets for local and CPU access classes
- registers memory-under-compute-node relationships
- adds node cache descriptors
- publishes performance coordinates

Hotplug support is handled by `hmat_callback()`, which finishes registration when a target’s NUMA node becomes online after initial table parsing.

## Dependencies
The file depends on ACPI SRAT/HMAT parsing infrastructure, NUMA PXM-to-node translation from `srat.c`, node/performance APIs, memory-tiering helpers, memregion/hmem support, and optional CXL consumers.

It also uses notifier infrastructure for node hotplug and memory-tier adistance calculation.

## Integration Points
This file is the bridge from firmware HMAT topology into Linux’s heterogeneous-memory view. It feeds:
- node performance attributes
- memory-node to compute-node relationships
- cache metadata
- hmem device/resource registration
- CXL-facing helper exports for generic-port coordinates and cache size

It also relies on SRAT-derived PXM mappings, making it tightly integrated with `srat.c`.

## Risks
The parser trusts a multi-stage firmware model: SRAT must describe domains coherently, HMAT must reference those domains correctly, and localities/caches must have valid lengths and units. Any mismatch can degrade attributes or abort HMAT usage.

The “best initiator” logic is subtle. It sorts initiators, filters on CPU presence for some access classes, and updates candidate bitmaps as better latency/bandwidth values are found. Bugs here would distort NUMA distance/performance policy rather than failing loudly.

Generic-port handling is another risk surface because it partially mirrors target logic while not requiring an online NUMA node.

## Test/Build Signals
Build-time signals include the `CONFIG_ACPI_HMAT` gate and the exported GPL namespace symbols used by CXL.

Runtime signals include successful `acpi/hmat` logs, populated node performance attributes, cache registration under node devices, registered hmem resources, and stable generic-port coordinate lookups for ACPI-described devices.
