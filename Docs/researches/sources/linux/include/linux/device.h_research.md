# Research: sources/linux/include/linux/device.h

## Purpose
`device.h` is the central driver-core header for `struct device`, device attributes, device links, subsystem interfaces, registration/lifetime APIs, binding helpers, firmware-node helpers, hotplug/offline control, device creation, and reference management.

## Important APIs/data structures
`struct device` embeds a `kobject` and contains parent, private core data, name/type, bus, driver, platform and driver data, driver override, mutex, supplier/consumer links, PM state/domain, DMA/IOMMU/MSI/NUMA/firmware fields, devres list, class, attribute groups, release callback, physical location, removability, flags, and many config-dependent fields.

Other key structures/enums include `struct subsys_interface`, `struct device_type`, `struct device_attribute`, `struct dev_ext_attribute`, `struct device_dma_parameters`, device-link state/flags, `struct dev_links_info`, MSI info, physical-location enums, `enum device_removable`, and `struct device_link`. APIs cover device sysfs attributes, initialization/add/register/delete/unregister, child iteration/search, rename/move/owner changes, lock helpers, hotplug locks, online/offline, fwnode/OF helpers, binding/probing, dynamic `device_create()`, groups, references, devtmpfs, shutdown, and device links.

## Control flow
Subsystem code initializes a device, sets bus/class/type/parent/resources, calls `device_add()` or `device_register()`, then driver core matches and binds drivers. During lifetime, code uses device locks, references, attributes, devres, firmware nodes, and links. Removal unbinds drivers, removes sysfs state, drops references, and eventually invokes release.

## Dependencies
It includes or depends on dev printk, energy model, resources, kobject/klist/list, lockdep, mutexes, PM, atomics, UID/GID, GFP, bus/class/devres/driver subheaders, cleanup guards, and architecture device data.

## Integration points
This is the primary integration surface for nearly every kernel bus, class, driver, DMA/IOMMU provider, PM domain, firmware interface, device link, sysfs attribute, and devres-managed resource.

## Risks
`struct device` lifetime is reference-counted through kobjects; missing `put_device()` or release callbacks leaks or crashes. Locking and driver override fields have dedicated helpers and should not be mutated directly. Device links can affect probing, runtime PM, and sync-state ordering. Many fields are conditional, so drivers must use helper accessors where provided.

## Test/build signals
Build signals include broad driver-core compilation across PM, NUMA, DMA, IOMMU, MSI, OF, and devtmpfs configs. Runtime signals include device registration/removal, sysfs attributes, probe/bind/unbind/reprobe, child iteration, online/offline, fwnode assignment, device links, and reference-release tests.
