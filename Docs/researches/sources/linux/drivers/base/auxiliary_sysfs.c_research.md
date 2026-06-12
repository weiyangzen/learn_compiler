# Research: sources/linux/drivers/base/auxiliary_sysfs.c

## Purpose
Adds optional per-IRQ sysfs entries under auxiliary devices so parent drivers can expose auxiliary-device interrupt numbers in a structured way.

## Important APIs/data structures
- `struct auxiliary_irq_info`: stores one sysfs attribute and its numeric name string.
- `auxiliary_irqs_group`: sysfs group named `"irqs"`.
- `auxiliary_irq_dir_prepare()`: lazily creates the group and initializes the per-device xarray.
- Public APIs `auxiliary_device_sysfs_irq_add()` and `auxiliary_device_sysfs_irq_remove()`.

## Control flow
- The first IRQ addition calls `auxiliary_irq_dir_prepare()`, which creates the `irqs` group once under `auxdev->dev` and initializes `auxdev->sysfs.irqs`.
- `auxiliary_device_sysfs_irq_add()` allocates metadata, inserts it into the xarray by IRQ number, then adds a file named with the IRQ value into the `irqs` group.
- `auxiliary_device_sysfs_irq_remove()` looks the IRQ up in the xarray, removes the sysfs file, and erases the xarray entry.

## Dependencies
- Public auxiliary-bus device structure fields, devm device-group helpers, sysfs helpers, xarray, mutex guards, and slab allocation.
- Only built when `CONFIG_AUXILIARY_BUS`, `CONFIG_SYSFS`, and `CONFIG_MODULES` make it through the `drivers/base/Makefile` conditionals.

## Integration points
- Extends the auxiliary bus with optional sysfs visibility for IRQ assignment without changing the generic matching/probing model.
- Designed for drivers that receive IRQs after the device object already exists and need late sysfs publication.

## Risks
- The API assumes callers do not add the same IRQ twice; duplicate additions are documented as invalid usage.
- The sysfs files have names but no show/store methods, so they are presence markers rather than rich attributes.
- Removal logs an error if the IRQ was never registered, which is helpful but indicates state drift in the caller.

## Test/build signals
- Runtime success is visible as `/sys/.../irqs/<irq-number>` entries under the auxiliary device.
- The presence of mutex-guarded one-time group creation is a strong signal that concurrent add operations were considered in the design.
