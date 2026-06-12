# Research: sources/linux/tools/testing/memblock/linux/memory_hotplug.h

## Purpose
Provides a minimal memory-hotplug header for the memblock simulator.

## Important APIs/data structures
Declares external `bool movable_node_enabled` and inline `movable_node_is_enabled()` returning that global. Includes NUMA, PFN, cache, and types headers.

## Control flow
The only function is a direct global read.

## Dependencies
Depends on simulator/kernel shim headers for `linux/numa.h`, `linux/pfn.h`, `linux/cache.h`, and `linux/types.h`. The global must be defined elsewhere.

## Integration points
Used by `linux/mmzone.h` and any memblock path checking movable-node state.

## Risks
Global state must be provided by test support; otherwise linking fails. The shim models only the boolean query, not real memory hotplug behavior.

## Test/build signals
Successful simulator link and tests involving movable-node options indicate the declaration remains compatible.
