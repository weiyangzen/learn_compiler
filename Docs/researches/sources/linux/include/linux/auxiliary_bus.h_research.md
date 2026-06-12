# Research: sources/linux/include/linux/auxiliary_bus.h

## Purpose

`auxiliary_bus.h` declares the auxiliary bus API. The auxiliary bus lets a parent driver expose subdevices that represent separable pieces of functionality, while keeping memory ownership and shared-object lifetime under the registering parent driver.

## Important APIs and Data Structures

`struct auxiliary_device` embeds `struct device`, a match name, an ID, and sysfs IRQ state containing an `xarray`, a mutex, and a directory-exists flag. `struct auxiliary_driver` contains probe, remove, shutdown, suspend, resume callbacks, a driver name, an embedded `struct device_driver`, and an auxiliary device ID table.

Important APIs include `auxiliary_device_init()`, `auxiliary_device_add()`, `auxiliary_device_delete()`, `auxiliary_device_uninit()`, `auxiliary_driver_register()`, `auxiliary_driver_unregister()`, `auxiliary_device_create()`, `auxiliary_device_destroy()`, `devm_auxiliary_device_create()`, `dev_is_auxiliary()`, and sysfs IRQ helpers. Inline helpers provide drvdata access and conversions between generic device/driver pointers and auxiliary types.

## Control Flow

Device registration is documented as a three-step process. The parent allocates and initializes an auxiliary device object, sets its name, ID, release callback, and parent device, calls `auxiliary_device_init()`, and then calls `auxiliary_device_add()`. Unregistration mirrors this with `auxiliary_device_delete()` followed by `auxiliary_device_uninit()`.

Driver registration wraps `__auxiliary_driver_register()` with `THIS_MODULE` and `KBUILD_MODNAME`. Matching is based on the device match name and the driver's `id_table`. Sysfs IRQ helpers are real declarations under `CONFIG_SYSFS` and compile to no-ops when sysfs is disabled. `module_auxiliary_driver()` wires a driver into standard module init/exit registration flow.

## Dependencies

The header includes `<linux/device.h>` and `<linux/mod_devicetable.h>`. It relies on the driver core, module ownership, device IDs, PM message types, xarrays, mutexes, sysfs support, and `KBUILD_MODNAME`.

The implementation behind these declarations manages bus registration, device naming, matching, sysfs IRQ directories, and managed resource cleanup.

## Integration Points

The auxiliary bus integrates parent drivers with child functionality drivers without requiring firmware enumeration. It is used where one physical or logical parent device exposes multiple independently driven subfunctions. Driver binding uses `struct auxiliary_device_id` tables and normal module device table support.

It also integrates with sysfs through optional IRQ index directories, with devres through `devm_auxiliary_device_create()`, and with module boilerplate through `module_auxiliary_driver()`.

## Risks

Lifetime management is the main risk. The registering parent owns the memory for the auxiliary device and shared objects, but the embedded `struct device` may outlive deletion until all references are released. The release callback must free the object, and parent drivers must unregister auxiliary devices before completing their own remove path.

Name and ID uniqueness are also important because duplicate match-name plus ID combinations fail device registration. Shared objects must remain valid at least as long as the auxiliary device is registered. Operations reachable after unregistration must continue to fail cleanly rather than dereferencing freed parent state.

## Test and Build Signals

Build signals include auxiliary bus users compiling with `CONFIG_SYSFS` enabled and disabled, plus module builds using `module_auxiliary_driver()`. Runtime signals include successful auxiliary device add/delete cycles, correct driver probing from ID tables, clean parent-driver removal, valid sysfs IRQ add/remove behavior, and absence of device reference leaks. No build or test was run for this report.
