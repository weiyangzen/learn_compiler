# Research: sources/linux/tools/perf/util/cpumap.h

## Purpose
Declares CPU map utilities and aggregation identity types used by perf.

## Important APIs/data structures
Defines `struct aggr_cpu_id` with thread, NUMA node, socket, die, cluster, cache, core, and CPU fields. Defines flexible `struct cpu_aggr_map`. Declares CPU map reconstruction, printing, online map access, topology id getters, aggregation map creation, id comparisons, and id builder callbacks.

## Control flow
The `cpu_aggr_map__for_each_idx` macro iterates aggregation entries. `cpu_map__is_dummy` inline detects pid-associated dummy CPU maps containing only CPU `-1`.

## Dependencies
Includes bool, stdio, and libperf cpumap definitions.

## Integration points
Used by stat aggregation modes, CPU topology readers, event metadata parsing, and CPU display code.

## Risks
An all-fields `-1` id means empty/no aggregation; callbacks must preserve that convention. Comments for `aggr_cpu_id__cpu` contain a duplicated core label, so implementation should be treated as authoritative.

## Test/build signals
Compile all aggregation callback users and test dummy map detection plus id equality/empty semantics.
