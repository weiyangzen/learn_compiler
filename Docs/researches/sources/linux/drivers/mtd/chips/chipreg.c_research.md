# Research: sources/linux/drivers/mtd/chips/chipreg.c

## Purpose
This file is the registry for map-based MTD chip drivers. It lets chip drivers register by name, lets map drivers probe by name, handles module autoloading, and destroys MTD devices created from map probes.

## Important APIs and Data Structures
- Global registry: `chip_drvs_list` protected by `chip_drvs_lock`.
- Registration APIs: `register_mtd_chip_driver` and `unregister_mtd_chip_driver`.
- Lookup helper: `get_mtd_chip_driver`.
- Public probe API: `do_map_probe(const char *name, struct map_info *map)`.
- Public destroy API: `map_destroy(struct mtd_info *mtd)`.

## Control Flow
Chip driver modules register their `struct mtd_chip_driver` objects into the global list. `do_map_probe` looks up a driver by name, requests a module of that name if not already registered, calls the driver's `probe` method, and releases the probe module reference. If probing succeeds, ownership is normally held by the actual flash driver via `map->fldrv`.

`map_destroy` retrieves the map from `mtd->priv`, calls the map flash driver's `destroy` hook if present, drops the driver's module reference, and frees the `mtd_info`.

## Dependencies
The code depends on kernel module reference counting, module autoload via `request_module`, spinlocks, linked lists, MTD `map_info`, and `struct mtd_chip_driver` declarations from MTD headers.

## Integration Points
All map-based chip drivers in this directory register through this registry, including CFI, JEDEC, RAM, ROM, and absent drivers. Board map drivers use `do_map_probe` to discover a usable MTD implementation and later call `map_destroy` after unregistering the MTD device.

## Risks
The registry uses a spinlock around list traversal and module reference acquisition; any change must preserve safe module lifetime. Probe modules can differ from final command-set modules, so reference balancing is easy to get wrong. `map_destroy` assumes the MTD device is already unregistered and that `mtd->priv` is still a valid `map_info`.

## Test and Build Signals
Build signal is successful linkage of exported registry symbols. Runtime signals include `do_map_probe` successfully autoloading chip modules, repeated register/unregister cycles, correct fallback to alternate probe names, and clean map destruction without module refcount leaks.
