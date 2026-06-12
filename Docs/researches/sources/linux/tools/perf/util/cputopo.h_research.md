# Research: sources/linux/tools/perf/util/cputopo.h

## Purpose
Declares topology containers and constructors for CPU, NUMA, and hybrid PMU topology.

## Important APIs/data structures
Defines `cpu_topology` with unique package, die, and core CPU-list arrays; `numa_topology_node` and flexible `numa_topology`; `hybrid_topology_node` and flexible `hybrid_topology`.

## Control flow
No implementation logic is present. APIs expose lazy online topology, constructors/destructors, SMT detection, core-wide selection checks, and topology deletion.

## Dependencies
Includes Linux integer types. Implementation supplies sysfs and PMU dependencies.

## Integration points
Used by perf code that needs topology metadata independent of the raw CPU map.

## Risks
Returned strings are owned by the topology object and freed by the matching delete function. Consumers must handle `NULL` constructors, especially when NUMA/hybrid information is unavailable.

## Test/build signals
Compile users of all topology structs and validate destructor usage for flexible-array allocations.
