# Research: sources/linux/include/linux/page-flags-layout.h

## Purpose
Defines how `struct page` flag bits are partitioned among zone, node, section, and last-CPU identifiers based on memory-model and NUMA configuration.

## Important APIs/data structures
Important macros compute `SECTIONS_WIDTH`, `NODES_WIDTH`, `ZONES_WIDTH`, `LAST_CPUPID_WIDTH`, shifts such as `ZONES_PGSHIFT`, masks such as `ZONES_MASK` and `NODES_MASK`, and overflow checks for page flag layout.

## Control flow
At compile time, configuration constants determine how many bits of `page->flags` are reserved for each encoded field; accessor macros in page flag code use the resulting shifts and masks.

## Dependencies
Depends on sparsemem, NUMA, zone count, cpupid, and architecture page flag bit availability configuration.

## Integration points
Integrates physical memory model metadata with the compact `page->flags` representation used by the MM subsystem.

## Risks
If configured widths exceed available flag bits, encoded zone/node/section data corrupts ordinary page flags or fails compile-time checks. Layout changes affect every page in the system.

## Test/build signals
Build signals are page flag layout compile checks. Runtime signals include correct `page_zone`, `page_to_nid`, and section lookups across memory hotplug and NUMA systems.
