# Research: sources/linux/drivers/md/dm-ps-io-affinity.c

## Purpose
`dm-ps-io-affinity.c` implements the `io-affinity` multipath selector, routing I/O to paths associated with the CPU currently issuing the I/O and falling back to local-node or any valid mapped path when no exact CPU mapping is usable.

## Important APIs/Data Structures
- `struct selector` contains `path_map[cpu]`, a cpumask of mapped CPUs, and `map_misses`.
- `struct path_info` stores a `dm_path`, cpumask, refcount, and failed flag.
- `ioa_create()` allocates the selector, per-CPU path map, and path mask.
- `ioa_add_path()` parses a cpumask argument and maps unmapped CPUs to a path.
- `ioa_select_path()` selects by current CPU, NUMA node, then global mapped CPU fallback.
- `ioa_fail_path()` and `ioa_reinstate_path()` toggle path availability.

## Control Flow
Each path is added with exactly one cpumask string. For every CPU in the mask, the selector records the path if that CPU is not already mapped and increments the path_info refcount. Destroy walks `path_mask` and drops one reference per CPU mapping, freeing each path_info when the last mapped CPU reference is gone.

Selection pins the current CPU with `get_cpu()`, checks the direct mapping, and returns it if not failed. If no mapping exists, `map_misses` increments. The selector then scans CPUs in the current NUMA node for a nonfailed mapped path, then scans all mapped CPUs, and finally returns `NULL` if no path is available.

## Dependencies
The file depends on the device-mapper path selector API, Linux cpumask/NUMA helpers, refcounting, module support, and current-CPU pinning APIs.

## Integration Points
The multipath core invokes this selector by name `io-affinity` and supplies one table argument per path. Status reports selector map misses for info output and prints each path cpumask for table output.

## Risks
There is no selector-wide lock around `failed` or path map reads, so it relies on the multipath path-selector callback context and simple bool updates being sufficient. Duplicate CPU mappings are ignored, which can leave paths unused if table arguments overlap. CPU hotplug/topology changes after table load are not remapped; `nr_cpu_ids` bounds are checked only when paths are added.

## Test/Build Signals
Signals include successful module build/registration, table creation with valid and invalid cpumasks, status output showing cpumasks and map misses, path selection from CPUs with and without exact mappings, and failover behavior when the mapped path is marked failed.
