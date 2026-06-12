# Research: sources/linux/drivers/edac/edac_device.h

## Purpose
This header defines the public data structures and APIs for the generic `edac_device` subsystem used by non-memory ECC/RAS components such as caches, DMA engines, switches, and PCIe interface blocks.

## Important APIs/data structures
- `struct edac_device_counter`: common CE/UE counter pair used at controller, instance, and block levels.
- `struct edac_dev_sysfs_attribute`: top-level per-controller sysfs attribute descriptor with `show`/`store` callbacks that operate on `edac_device_ctl_info`.
- `struct edac_dev_sysfs_block_attribute`: leaf-block sysfs attribute descriptor with `show` callback against a block kobject.
- `struct edac_device_block`: leaf node in the hierarchy, holding block counters, optional extra attributes, and its own kobject.
- `struct edac_device_instance`: mid-level node containing a set of blocks plus aggregate counters and a kobject.
- `struct edac_device_ctl_info`: top-level registration object, containing policy fields, optional polling callback, device identity strings, private data, instance/block arrays, and the root kobject.
- API declarations include allocation, add/delete, CE/UE reporting helpers, and device-index allocation.

## Control flow
- Low-level drivers are expected to allocate a controller with `edac_device_alloc_ctl_info()`, populate identity fields and callback pointers, then register it with `edac_device_add_device()`.
- The hierarchy modeled by this header is two-level below the controller root: controller -> instances -> blocks.
- Drivers report events through `edac_device_handle_ce_count()` or `edac_device_handle_ue_count()`, or the inline single-event wrappers `edac_device_handle_ce()` and `edac_device_handle_ue()`.
- Removal is done by `edac_device_del_device()` followed by `edac_device_free_ctl_info()`.

## Dependencies
- Generic kernel device/kobject/list/sysfs/workqueue infrastructure.
- Shared EDAC constants from `<linux/edac.h>`, including name-length limits and layer naming.
- Implementation support in `edac_device.c` and `edac_device_sysfs.c`.

## Integration points
- The header exposes both the legacy hierarchy-based EDAC device API and the linkage to the wider EDAC subsystem via exported symbols like `edac_layer_name`.
- The presence of `edac_check` and delayed-work fields in `edac_device_ctl_info` makes polling a first-class integration model for low-level drivers.
- The `sysfs_attributes` and `block_attributes` hooks let individual drivers extend the generic hierarchy with device-specific controls.

## Risks
- This API predates newer device-model conventions and carries a custom hierarchy and lifetime model around kobjects, so misuse can create ownership bugs.
- The two-level instance/block model is flexible but fixed; drivers with more irregular topologies must adapt themselves to it.
- `__edac_device_free_ctl_info()` assumes the constituent allocations share one lifetime, which callers must honor.

## Test/build signals
- Pure header, so build signals are its exported declarations and the many subsystem files that include it.
- Runtime behavior implied by this header is visible in the `/sys/devices/system/edac/...` hierarchy created by the implementation.
