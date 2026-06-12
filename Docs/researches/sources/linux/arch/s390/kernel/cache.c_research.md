# Research: sources/linux/arch/s390/kernel/cache.c

## Purpose
This file queries s390 cache topology through the ECAG instruction and populates the generic Linux cacheinfo model and textual cache reporting.

## Important APIs/data structures
Key local types are `struct cache_info` and `union cache_topology`, which decode the raw ECAG topology word. Important entry points are `show_cacheinfo(struct seq_file *m)`, `init_cache_level(unsigned int cpu)`, and `populate_cache_leaves(unsigned int cpu)`. Internal helpers include `get_cache_type()`, `ecag()`, and `ci_leaf_init()`.

## Control flow
`init_cache_level()` reads the topology word with `ecag(EXTRACT_TOPOLOGY, ...)`, walks levels until no cache is reported, and sets `num_levels` and `num_leaves`, accounting for split instruction/data caches. `populate_cache_leaves()` iterates those levels again, initializes each `struct cacheinfo` leaf through `ci_leaf_init()`, and marks whether it should appear as private or shared in sysfs. `show_cacheinfo()` formats the populated generic cacheinfo list for textual reporting.

## Dependencies
It depends on the generic cacheinfo core (`<linux/cacheinfo.h>`), CPU topology helpers, `seq_file`, and the s390 facility/ECAG support in `asm/facility.h`.

## Integration points
This file feeds Linux sysfs cache topology, `/proc`-style architecture reporting, and any code that relies on `cpu_cacheinfo` for scheduling or topology awareness.

## Risks
The implementation assumes ECAG availability and correct interpretation of s390 cache topology encodings. Wrong scope/type decoding would create misleading sysfs cache hierarchies. Shared-vs-private handling is also mapped through `disable_sysfs`, which is easy to misread if the generic cacheinfo conventions change.

## Test/build signals
There are no direct tests. Runtime validation comes from correct cacheinfo sysfs output and sensible textual cache reports across different s390 machines.
