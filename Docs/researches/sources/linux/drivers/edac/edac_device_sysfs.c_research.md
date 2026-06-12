# Research: sources/linux/drivers/edac/edac_device_sysfs.c

## Purpose
This file implements the sysfs and kobject plumbing for legacy `edac_device` instances. It creates the controller root under the EDAC bus, exposes policy counters/knobs, builds instance and block subtrees, and tears everything down with explicit reference-count choreography.

## Important APIs/data structures
- Controller-level attributes: `log_ue`, `log_ce`, `panic_on_ue`, and `poll_msec`, each backed by `edac_device_ctl_*_show/store()` helpers.
- `struct ctl_info_attribute`, `struct instance_attribute`, and block attribute wrappers: glue between raw sysfs attributes and typed EDAC structures.
- `ktype_device_ctrl`, `ktype_instance_ctrl`, and `ktype_block_ctrl`: kobject types that define release handlers, sysfs ops, and default attribute groups.
- `edac_device_register_sysfs_main_kobj()` / `edac_device_unregister_sysfs_main_kobj()`: root-kobject lifecycle management for the controller object.
- `edac_device_create_block()/delete_block()`, `edac_device_create_instance()/delete_instance()`, and `edac_device_create_sysfs()/remove_sysfs()`: hierarchy constructors/destructors.

## Control flow
- `edac_device_register_sysfs_main_kobj()` obtains the EDAC bus root, bumps the module reference count, initializes the controller kobject, and adds it under the EDAC hierarchy.
- When a controller is added, `edac_device_create_sysfs()` first adds any driver-defined top-level attributes, then creates a `device` symlink to the underlying kernel device, and finally creates all instances and nested blocks.
- Instance creation grabs an extra reference on the main kobject, registers the instance node, and then registers each block beneath it.
- Block creation can attach additional driver-specific files after the standard `ce_count`/`ue_count` attributes are present.
- Remove unwinds in reverse order: delete main attributes, remove the symlink, destroy all blocks, then destroy all instances.
- Kobject release handlers propagate reference drops back to the main controller kobject, and the main controller release ultimately drops the EDAC module reference and frees the allocation.

## Dependencies
- Generic kobject/sysfs APIs and the EDAC bus root from `edac_get_sysfs_subsys()`.
- Data structures from `edac_device.h`.
- Shared EDAC debug/logging helpers.

## Integration points
- Low-level `edac_device` drivers use this file indirectly through `edac_device_add_device()` and `edac_device_free_ctl_info()`.
- Driver-supplied `sysfs_attributes` and `block_attributes` arrays are inserted into the generic hierarchy at well-defined points.
- The `poll_msec` store path calls back into `edac_device_reset_delay_period()`, coupling sysfs configuration directly to the polling workqueue in `edac_device.c`.

## Risks
- Lifetime management depends on explicit reference-count transfers between main, instance, and block kobjects; mistakes here are subtle and historically fragile.
- Attribute parsing still uses older helpers such as `simple_strtoul()`, so input validation is minimal.
- Partial failure during block or instance creation requires manual unwind code, which is correct here but easy to regress.

## Test/build signals
- Build success is evidenced by exported sysfs registration helpers and default attribute groups for controller/instance/block nodes.
- Runtime validation is straightforward by inspecting the EDAC device hierarchy and confirming policy knobs and count files appear where expected.
