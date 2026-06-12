# Research: sources/linux/drivers/base/cacheinfo.c

## Purpose
`cacheinfo.c` builds the kernel's generic CPU cache topology model and publishes it in sysfs. It merges cache-level discovery from ACPI, device tree, and architecture-specific hooks, computes cache-sharing masks, creates `cpuX/cache/indexY` devices, and updates derived per-CPU cache-slice metrics during CPU hotplug.

## Important APIs and Data Structures
- Per-CPU state lives in `struct cpu_cacheinfo` stored in `ci_cpu_cacheinfo`; each instance tracks `num_levels`, `num_leaves`, an allocated `struct cacheinfo` array, and hotplug/publication state.
- `struct cacheinfo` leaf entries hold the cache's level, type, size, associativity, line size, set count, firmware token, optional stable cache ID, shared CPU mask, and visibility flags.
- Discovery and population entry points: `fetch_cache_info()`, `detect_cache_attributes()`, `init_of_cache_level()`, `cache_setup_acpi()`, `early_cache_level()`, `init_cache_level()`, `populate_cache_leaves()`.
- Topology queries: `get_cpu_cacheinfo()`, `last_level_cache_is_valid()`, `last_level_cache_is_shared()`.
- Sysfs/publication helpers: `cache_add_dev()`, `cpu_cache_sysfs_init()`, `cpu_cache_sysfs_exit()`, plus the per-attribute show methods and attribute-group selectors.
- Hotplug integration: `cacheinfo_cpu_online()`, `cacheinfo_cpu_pre_down()`, and `cacheinfo_sysfs_init()` registering a `CPUHP_AP_BASE_CACHEINFO_ONLINE` state.

## Control Flow
- Early sizing/allocation begins in `fetch_cache_info()`. It prefers ACPI if enabled, otherwise DT via `init_of_cache_level()`, and falls back to arch hooks through `early_cache_level()`. Once leaf counts are known it allocates the `struct cacheinfo` array.
- Full cache discovery begins in `detect_cache_attributes()`. `init_level_allocate_ci()` reconciles early and final level counts, possibly reallocates the per-CPU leaf array, then `populate_cache_leaves()` fills architecture-specific fields if the LLC is not already considered valid.
- Generic sharing metadata is finalized by `cache_shared_cpu_map_setup()`. It lazily populates DT/ACPI properties if needed, walks online siblings, matches leaves by level/type and either cache ID or firmware token, updates each leaf's `shared_cpu_map`, and tracks the maximum coherency line size globally in `coherency_max_size`.
- Device-tree parsing is split across `init_of_cache_level()` and `cache_setup_of_node()`. The first counts levels and leaves by walking cache nodes; the second maps each cache node into a leaf entry and fills size, line size, set count, associativity, and stable IDs.
- ACPI and architecture hooks are intentionally weak. `cache_setup_acpi()`, `early_cache_level()`, `init_cache_level()`, and `populate_cache_leaves()` default to `-ENOTSUPP`/`-ENOENT` so architectures can override only the parts they need.
- Sysfs publication starts with `cache_add_dev()`: create `cpuX/cache`, then create child devices `index0..indexN` for each visible cache leaf, using `cache_get_attribute_groups()` to combine the common attributes with optional arch-private groups from `cache_get_priv_group()`.
- Hotplug online path is `cacheinfo_cpu_online()`: detect attributes, create sysfs devices, then recompute per-CPU data slice size for all CPUs sharing the last-level cache.
- Hotplug teardown path is `cacheinfo_cpu_pre_down()`: find a surviving sibling's LLC map if needed, unregister sysfs devices, clear sharing data via `free_cache_attributes()`, then recompute slice sizes for remaining CPUs.

## Dependencies
- Firmware discovery uses DT (`CONFIG_OF`, `of_find_next_cache_node()`, `of_property_read_u32()`) and ACPI (`acpi_get_cache_info()`, `cache_setup_acpi()`).
- CPU topology and hotplug infrastructure are central: `for_each_online_cpu`, `cpumask_*`, `get_cpu_device()`, and `cpuhp_setup_state()`.
- Architecture hooks are expected to supply level detection and leaf population where firmware data is incomplete.
- Sysfs publication depends on generic device creation helpers such as `cpu_device_create()` and standard device attributes.

## Integration Points
- Architecture code integrates through the weak hooks and optional private attribute groups, making this file the common publication layer rather than the sole source of truth.
- Firmware parsers feed stable cache identity into scheduler- and topology-facing queries like `last_level_cache_is_shared()`.
- The cache devices appear under CPU devices in sysfs, so user space tools that inspect `/sys/devices/system/cpu/cpu*/cache` depend on this file's attribute definitions and visibility rules.
- `setup_pcp_cacheinfo()` is invoked after slice-size recomputation, so per-CPU page allocator tuning can react to cache topology updates.

## Risks
- Discovery is layered and partially optional. Incorrect arch overrides, incomplete firmware descriptions, or stale early allocation assumptions can leave leaf arrays allocated but semantically wrong.
- Shared-cache detection depends on matching level/type plus either `CACHE_ID` or `fw_token`. If firmware does not provide stable identifiers, CPUs may be grouped incorrectly.
- Sysfs visibility is data-driven. A partially populated leaf can silently hide attributes, which is safer than exposing bogus values but makes regressions less obvious.
- CPU hotplug modifies shared masks and sysfs devices concurrently with topology consumers, so mismatched online/offline bookkeeping would produce stale sharing maps or slice sizes.

## Test and Build Signals
- Build-time signals include `CONFIG_OF`, `CONFIG_ACPI`, and arch-provided overrides; missing override implementations still compile because the defaults are weak stubs.
- Runtime signals are explicit in sysfs: successful bring-up creates `cpuX/cache/indexY` directories with attributes like `level`, `type`, `size`, `shared_cpu_map`, and policy fields when populated.
- Hotplug is the main validation path. CPU online should create cache sysfs entries and update sharing masks; CPU pre-down should remove them cleanly without leaving stale masks.
- There are no local unit tests here. Failures typically surface as missing or inconsistent cache directories, warnings like `Unable to detect cache hierarchy`, or incorrect cache-sharing behavior observed by higher-level topology users.
