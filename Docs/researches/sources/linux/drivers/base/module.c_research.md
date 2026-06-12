# Research: sources/linux/drivers/base/module.c

## Purpose
This file maintains sysfs links between device drivers and the modules that provide them. It gives each driver a `module` link and, under the owning module, a `drivers/<bus>:<driver>` backlink.

## Important APIs/Data Structures
- `module_add_driver(struct module *mod, const struct device_driver *drv)`: create module-driver sysfs links.
- `module_remove_driver(const struct device_driver *drv)`: remove those links.
- `make_driver_name()`: formats the `<bus>:<driver>` link name.
- `module_create_drivers_dir()`: lazily creates the `drivers` kobject directory under a module kobject.
- Uses `struct module_kobject` attached either to a loadable module or a synthetic built-in module entry.

## Control Flow
- `module_add_driver()` returns immediately for `NULL` drivers.
- It resolves the module kobject from either the explicit `mod` argument or `drv->mod_name` via `lookup_or_create_module_kobject()` for built-in drivers.
- It first creates a `module` symlink from the driver kobject to the module kobject.
- It then allocates the `<bus>:<driver>` name, ensures the module has a `drivers` directory, and adds the backlink from that directory to the driver kobject.
- Error handling unwinds in reverse order by removing the `module` link and freeing the generated name.
- `module_remove_driver()` removes the forward `module` link unconditionally, resolves the relevant module kobject, rebuilds the driver name, and removes the backlink if the `drivers` directory exists.

## Dependencies
- Driver core internals from `base.h`, especially `lookup_or_create_module_kobject()`.
- Sysfs and kobject APIs: `sysfs_create_link()`, `sysfs_remove_link()`, `kobject_create_and_add()`, `kobject_put()`.
- Kernel allocation helpers: `kasprintf()`, `kfree()`.

## Integration Points
- Called from driver registration/removal paths in the driver core to keep `/sys/module/.../drivers/` and driver directories synchronized.
- Supports both loadable modules (`drv->owner`) and built-in drivers (`drv->mod_name` plus a synthetic module kobject).
- Stores the discovered built-in module kobject in `drv->p->mkobj` so removal can find it later.

## Risks
- Link naming depends on `drv->bus->name` and `drv->name`; malformed or unexpectedly duplicated names will surface directly in sysfs.
- Built-in module support relies on cached `drv->p->mkobj`; if surrounding lifetime rules change, removal could lose the backlink target.
- Failure after creating the forward `module` link but before creating the backlink leaves cleanup paths critical.

## Test/Build Signals
- No local tests are defined; validation is mostly through sysfs layout after driver registration and unregistration.
- Good runtime checks are:
  registering a loadable platform driver, registering a built-in driver, and verifying `/sys/bus/.../drivers/.../module` plus `/sys/module/.../drivers/`.
- The file is small and tightly scoped, so regression risk is concentrated in driver core registration flows rather than build logic.
