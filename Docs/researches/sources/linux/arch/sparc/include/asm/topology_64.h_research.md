# Research: sources/linux/arch/sparc/include/asm/topology_64.h

## Purpose
SPARC64 NUMA and package/core topology helpers, including PCI-bus to node mapping hooks.

## Important APIs/Data Structures
- Key macros/constants: `cpumask_of_node`, `cpumask_of_pcibus`, `node_distance`, `topology_physical_package_id`, `topology_core_id`, `topology_core_cpumask`, `topology_core_cache_cpumask`, `topology_sibling_cpumask`.
- Exported or inline entry points: `pcibus_to_node`, `__node_distance`.
- Important data structures/types: `pci_bus`, `cpumask`.

## Control Flow
Control flow is almost entirely inherited from the generic header being included. This file exists so SPARC can opt into that flow while still reserving space for local constants or overrides.

## Dependencies
- Direct includes: `<asm/mmzone.h>`, `<asm-generic/topology.h>`, `<asm/cpudata.h>`.
- Generic-header reuse is part of the contract, so behavior is inherited rather than fully local.
- Several symbols are declarations only, so link-time satisfaction from other SPARC objects is required.

## Integration Points
It ties NUMA node accounting to CPU/package/core topology and also to PCI-bus locality queries.

## Risks
- Most symbols here are low-level ABI or MM contracts, so even small field or bit changes can silently break assembly code or generic helpers that assume exact layouts.
- The header is macro-heavy, which increases the chance of type surprises, double evaluation, or include-order coupling if callers are not disciplined.
- There is explicit 32-bit versus 64-bit split behavior here, so parity bugs across the two variants are a realistic maintenance risk.

## Test/Build Signals
This is a SPARC64 header with include guards and mostly compile-time surface area, so the first build signal is successful inclusion in the architecture objects that consume it. Because it leans on `asm-generic` infrastructure, generic subsystem compile coverage is part of its effective test surface.
