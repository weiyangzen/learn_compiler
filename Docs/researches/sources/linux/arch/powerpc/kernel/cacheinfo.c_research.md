# Research: sources/linux/arch/powerpc/kernel/cacheinfo.c

## Purpose
Builds the PowerPC CPU cache topology model exposed in sysfs, translating device-tree cache descriptions into per-CPU cache directories and shared-cache relationships that match the generic Linux cacheinfo interface.

## Important APIs/Data Structures
- Key macros: pr_fmt(fmt), CACHE_TYPE_UNIFIED, CACHE_TYPE_UNIFIED_D, CACHE_TYPE_INSTRUCTION, CACHE_TYPE_DATA
- Declared types: struct cache_dir, struct kobject, struct cache_index_dir, struct cache_index_dir, struct kobject, struct cache_index_dir, struct cache, struct cache_type_info
- Exported declarations: static DEFINE_PER_CPU(struct cache_dir *, cache_dir_pcpu);; static LIST_HEAD(cache_list);; return container_of(k, struct cache_index_dir, kobj);; INIT_LIST_HEAD(&cache->list);; list_add(&cache->list, &cache_list);; cache_init(cache, type, level, ofnode, group_id);; cache_type_string(cache));; cache_type_string(cache), cache->ofnode);
- Main functions: release_cache_debugcheck, release_cache, cache_cpu_set, cache_size, cache_size_kb, cache_get_line_size, cache_nr_sets, cache_associativity, cache_node_is_unified, cache_is_unified_d

## Control Flow
Hotplug-driven entry points such as `cacheinfo_cpu_online()` discover or reuse cache objects, link local hierarchies, and create `index*` sysfs directories with attribute show methods for size, line size, sets, associativity, type, level, and shared CPU maps. `cacheinfo_cpu_offline()` tears down per-CPU directories and releases cache objects when their `shared_cpu_map` becomes empty. Helper paths read OF properties, determine unified versus split caches, compute thread-sharing group IDs, and maintain a global list of cache objects.

## Dependencies
- Includes: #include <linux/cpu.h>, #include <linux/cpumask.h>, #include <linux/kernel.h>, #include <linux/kobject.h>, #include <linux/list.h>, #include <linux/notifier.h>, #include <linux/of.h>, #include <linux/percpu.h>, #include <linux/slab.h>, #include <asm/cputhreads.h>
- Notable compile-time symbols: pr_fmt(fmt), CACHE_TYPE_UNIFIED, CACHE_TYPE_UNIFIED_D, CACHE_TYPE_INSTRUCTION, CACHE_TYPE_DATA

## Integration Points
Ties together OF cache nodes, CPU hotplug, kobject/sysfs lifetime management, cpumask accounting, and PowerPC thread-topology helpers from `asm/cputhreads.h` and `asm/smp.h`. The public hooks declared in `cacheinfo.h` are called from broader CPU online/offline and rebuild flows.

## Risks
Incorrect cache sharing or lifetime management can misreport topology to userspace or leak/free cache objects at the wrong time. Because the model is assembled from device-tree properties, malformed firmware descriptions or missing properties degrade functionality in platform-specific ways.

## Test/Build Signals
Build coverage requires `cacheinfo.o` plus sysfs and OF support. Runtime signals include populated `/sys/devices/system/cpu/cpu*/cache`, correct shared CPU masks on SMT systems, and hotplug tests that online/offline CPUs without leaving stale cache directories.
