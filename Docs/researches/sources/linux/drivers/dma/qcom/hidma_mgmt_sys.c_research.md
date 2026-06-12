# Research: sources/linux/drivers/dma/qcom/hidma_mgmt_sys.c

## Purpose
This file implements the HIDMA management sysfs interface. It publishes controller-wide read-mostly attributes plus per-channel `priority` and `weight` knobs, and reuses `hidma_mgmt_setup()` to validate and reprogram hardware whenever writable attributes change.

## Important APIs/Data Structures
- `struct hidma_chan_attr` extends a `kobj_attribute` with the owning `hidma_mgmt_dev` and channel index for per-channel sysfs files.
- `struct hidma_mgmt_fileinfo` maps an attribute name to permission bits and getter/setter callbacks.
- `IMPLEMENT_GETSET` generates controller-wide getter/setter pairs that update `struct hidma_mgmt_dev` fields and then call `hidma_mgmt_setup()`.
- `set_priority()` and `set_weight()` provide indexed per-channel mutation with rollback on failure.
- `hidma_mgmt_init_sys()` is the exported initializer that builds the `chanops/chanN` kobject hierarchy and populates all attributes.

## Control Flow
- `hidma_mgmt_init_sys()` allocates the `chroots` array, creates a top-level `chanops` kobject under the platform device, then creates `chan0..chanN-1` child kobjects.
- It populates controller-wide attributes using `create_sysfs_entry()` and the `hidma_mgmt_files[]` table.
- It then adds per-channel `priority` and `weight` files through `create_sysfs_entry_channel()`.
- Reads flow through `show_values()` or `show_values_channel()`, which compare attribute names and print current values from `struct hidma_mgmt_dev`.
- Writes flow through `set_values()` or `set_values_channel()`, parse an integer with `kstrtoul()`, update the in-memory field, and call `hidma_mgmt_setup()`; failures restore the previous value.

## Dependencies
- Depends on `hidma_mgmt.h`, especially `struct hidma_mgmt_dev` and `hidma_mgmt_setup()`.
- Uses sysfs and kobject APIs plus generic string comparison and integer parsing helpers.
- Relies on the management core to do all real validation and register programming.

## Integration Points
- Extends the management driver with a user-space control plane rooted under the HIDMA management platform device.
- Controller-wide and per-channel sysfs writes both route back to `hidma_mgmt_setup()`, so this file is a thin policy mutation layer rather than an MMIO layer.
- The created `chanops/chanN` hierarchy directly mirrors the `dma_channels` count discovered in probe.

## Risks
- Attribute dispatch is string-name-based, so renaming an attribute without updating the lookup tables breaks read/write handling.
- Sysfs writes reapply the whole management configuration, not just one field, so failures can be caused by unrelated existing state as well as the new value.
- The file creates kobjects but does not implement an explicit teardown path; it relies on the device lifetime and devm allocations.

## Test/Build Signals
- Build signal: this file is linked into the HIDMA management driver and exports `hidma_mgmt_init_sys()`.
- Runtime signal: a successful management probe should create controller-wide attributes plus `chanops/chanN/priority` and `chanops/chanN/weight` sysfs files.
- Functional signal: writable sysfs entries should reject invalid values via `hidma_mgmt_setup()` and preserve the old configuration on failure.

