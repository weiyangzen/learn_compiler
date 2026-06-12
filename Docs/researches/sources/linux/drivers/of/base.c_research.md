# Research: sources/linux/drivers/of/base.c

## Purpose
`base.c` is the central live Device Tree access layer. It owns global OF roots and lookup state, exposes node/property search helpers, status and compatible matching, alias handling, phandle parsing, property mutation, console selection, cache topology helpers, and ID-map translation for bindings such as `iommu-map` and `msi-map`.

## Important APIs/Data Structures
- Globals: `of_root`, `of_chosen`, `of_aliases`, `of_stdout`, `aliases_lookup`, `of_kset`, `of_mutex`, and `devtree_lock`.
- Cell helpers: `of_bus_n_addr_cells()`, `of_n_addr_cells()`, `of_bus_n_size_cells()`, `of_n_size_cells()`.
- Lookup APIs: `of_find_property()`, `of_get_property()`, `of_find_all_nodes()`, `of_find_node_opts_by_path()`, `of_find_node_by_name()`, `of_find_node_by_type()`, `of_find_compatible_node()`, `of_find_node_with_property()`, `of_find_node_by_phandle()`.
- Match/status APIs: `of_device_is_compatible()`, `of_device_compatible_match()`, `of_match_node()`, `of_machine_*()`, `of_device_is_available()`, `of_device_is_big_endian()`.
- Tree walking APIs: `of_get_parent()`, `of_get_next_parent()`, `of_get_next_child()`, `of_get_next_available_child()`, `of_get_next_reserved_child()`, `of_get_next_cpu_node()`, `of_get_child_by_name()`.
- Phandle parsing: `of_phandle_iterator_*()`, `__of_parse_phandle_with_args()`, `of_parse_phandle_with_args_map()`, `of_count_phandle_with_args()`.
- Mutation: `__of_add_property()`, `of_add_property()`, `__of_remove_property()`, `of_remove_property()`, `__of_update_property()`, `of_update_property()`.
- Alias and console APIs: `of_alias_scan()`, `of_alias_get_id()`, `of_alias_get_highest_id()`, `of_console_check()`.
- Misc: `of_find_next_cache_node()`, `of_find_last_cache_level()`, `of_map_id()`.

## Control Flow
Boot flow calls `of_core_init()` after the tree exists. It registers platform reconfiguration notifiers, creates `/sys/firmware/devicetree`, attaches existing nodes to sysfs, seeds a small phandle cache, and creates the legacy `/proc/device-tree` symlink. Runtime readers take `devtree_lock` while traversing parent/child/sibling/property pointers and use `of_node_get()`/`of_node_put()` to balance references. Mutators take `of_mutex`, update the raw tree under `devtree_lock`, update sysfs, then emit reconfiguration notifications via `of_property_notify()`.

Path lookup handles full paths, aliases, and trailing option strings separated by `:`. Compatible matching scores earlier compatible strings higher than later ones and combines compatible/type/name matches. Phandle parsing iterates be32 lists, resolves provider nodes, reads provider `#*-cells`, and optionally applies `<stem>-map`, `<stem>-map-mask`, and `<stem>-map-pass-thru` translations until a final provider is reached.

## Dependencies
This file depends on Linux OF public APIs, `of_private.h`, kobject/sysfs support through `of_kset`, procfs for the ABI symlink, console registration, CPU helpers, graph helpers, slab allocation, string helpers, and lock primitives. It also calls implementation hooks defined elsewhere in the OF subsystem: sysfs attach/detach/update helpers, dynamic-tree notification, DMA/platform notifier registration, and CPU-node helpers.

## Integration Points
Most OF users integrate through this file. Platform and driver matching use `of_match_node()` and root machine matching. Bus and platform code uses alias IDs, status checks, endian checks, phandle parsing, and `of_map_id()`. Dynamic tree and overlay code relies on the unlocked `__of_*` helpers and notifier path. Sysfs exposure is delegated to `kobj.c`; tree construction and alias discovery are driven by `fdt.c`; CPU helpers in `cpu.c` depend on the CPU iterator.

## Risks
The locking contract is subtle: raw pointer walks require `devtree_lock`, while structural mutations require `of_mutex` plus the raw lock internally. Property removal deliberately moves entries to `deadprops` because external callers may hold value pointers. Phandle cache entries must be invalidated on detach and phandle property changes. `of_parse_phandle_with_args_map()` has many malformed-DT exits and must drop all node references correctly. Default `#address-cells`/`#size-cells` fallback is deprecated and warns except for excluded platforms. `of_map_id()` can silently bypass translation when no map is present and only an output ID is requested.

## Test/Build Signals
Build coverage comes from broad OF users across platform, interrupt, DMA, CPU, and module code. KUnit coverage in this subset indirectly exercises root lookup and exported-for-KUnit address bounds helpers. Useful runtime signals are `WARN_ONCE()` for missing cell counts, `pr_err()` for malformed phandle maps or ID maps, and notifier side effects when dynamic tree changes are enabled.
