# Research: sources/linux/arch/powerpc/include/asm/mmzone.h

## Purpose
Adds PowerPC NUMA and memory-hotplug helpers on top of generic MM zone support. Its main purpose is to expose platform-specific limits for hot-add memory sizing while falling back cleanly when NUMA or memory hotplug is absent.

## Important APIs/Data Structures
Important symbols are the NUMA globals `numa_cpu_lookup_table[]` and `node_to_cpumask_map[]`, plus the helper macros/functions `memory_hotplug_max()` and `hot_add_drconf_memory_max()`.

## Control Flow
Compile-time control flow selects between NUMA-aware externs and simple `memblock_end_of_DRAM()` fallbacks. Runtime callers in hotplug code can use the helpers to ask for the maximum addressable or hot-add memory boundary without caring which configuration produced it.

## Dependencies
Dependencies include `linux/cpumask.h`, NUMA configuration, memory hotplug configuration, and `memblock_end_of_DRAM()` from generic memory initialization.

## Integration Points
This header integrates PowerPC-specific memory hotplug limits into generic MM/hotplug code and NUMA topology management.

## Risks
Risk is low but configuration-sensitive. The fallback macro path is simple, but callers must understand that `hot_add_drconf_memory_max()` only exists as a real function in the NUMA plus memory-hotplug case.

## Test/Build Signals
Build signals should cover NUMA on/off and memory-hotplug on/off. Runtime validation should include DRCONF/hotplug capable platforms and basic topology lookups on NUMA systems.
