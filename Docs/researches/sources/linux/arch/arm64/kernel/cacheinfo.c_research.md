# Research: sources/linux/arch/arm64/kernel/cacheinfo.c

## Purpose
- Discovers ARM64 cache topology from CLIDR_EL1 and optional firmware metadata, then populates the generic cacheinfo structures.

## Important APIs/data structures
- `cache_line_size()` exports the effective coherency line size.
- `early_cache_level()` and `init_cache_level()` fill `struct cpu_cacheinfo` level and leaf counts.
- `populate_cache_leaves()` constructs leaf entries with type and level metadata.

## Control flow
- `detect_cache_level()` walks cache levels up to seven, reads cache type from `clidr_el1`, and counts one leaf for unified caches or two leaves for separate instruction and data caches.
- `init_cache_level()` optionally augments CLIDR-derived levels with extra unified external-cache levels described by DT or ACPI firmware data.
- `populate_cache_leaves()` iterates levels again and fills the generic `info_list` entries in order.

## Dependencies
- Depends on ACPI or DT cache-info helpers, generic cacheinfo structures, and the CLIDR system register.

## Integration points
- Feeds the generic Linux cacheinfo subsystem, which is consumed by sysfs, scheduling heuristics, and tooling.

## Risks
- Firmware may describe outer caches not present in CLIDR, so the file has to merge hardware and firmware views carefully.
- Leaf counting mistakes can desynchronize allocation size from population order.

## Test/build signals
- Successful cacheinfo sysfs population and boot-time topology bring-up are practical runtime signals.
