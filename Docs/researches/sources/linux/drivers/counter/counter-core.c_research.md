# Research: sources/linux/drivers/counter/counter-core.c

## Purpose
This file is the generic Counter subsystem core. It owns Counter device allocation, ID assignment, bus and chrdev registration, managed-resource wrappers, and the two-stage register/unregister flow used by all Counter drivers in this subset.

## Important APIs/Data Structures
- `struct counter_device_allochelper` embeds `struct counter_device` plus aligned private storage returned by `counter_priv()`.
- `counter_alloc()`, `counter_put()`, `counter_add()`, and `counter_unregister()` are the main lifecycle APIs.
- `devm_counter_alloc()` and `devm_counter_add()` wrap that lifecycle with devres-managed cleanup.
- Global state includes `counter_ida`, `counter_bus_type`, and the allocated chrdev region `counter_devt`.

## Control Flow
- `counter_init()` registers the synthetic `counter` bus and allocates a block of up to 256 chrdev minors.
- `counter_alloc()` allocates zeroed memory, reserves a unique ID with `ida_alloc()`, initializes `ops_exist_lock`, sets device type and bus, assigns a `devt`, and calls `counter_chrdev_add()` before `device_initialize()`.
- Drivers populate the returned `struct counter_device` and then call `counter_add()` or `devm_counter_add()`. `counter_add()` first builds sysfs metadata through `counter_sysfs_add()` and then makes the device live with `cdev_device_add()`.
- `counter_unregister()` performs the inverse live-device teardown with `cdev_device_del()`, then sets `counter->ops = NULL` under `ops_exist_lock` and wakes blocked event readers so chrdev consumers see device removal.
- Final memory release happens in `counter_device_release()`, which removes chrdev state, frees the ID, and `kfree()`s the helper allocation.

## Dependencies
- Depends on `counter-chrdev.h` and `counter-sysfs.h` for the two user-facing interfaces built on top of the core object.
- Uses the driver model (`struct device`, `struct device_type`, `struct bus_type`), `ida`, chrdev helpers, and devres.
- All hardware drivers depend on the exported `COUNTER` namespace symbols from this file.

## Integration Points
- Every Counter hardware driver in the listed `drivers/counter` subset allocates its device through `devm_counter_alloc()` or related helpers and registers it with `devm_counter_add()` or `counter_add()`.
- `counter_priv()` is the standard bridge from generic `struct counter_device` back to driver-private state.
- The bus name `"counter"` and chrdev naming pattern `"counter%d"` define the subsystem's visible identity.

## Risks
- Registration is intentionally split into allocate/populate/add; drivers that forget the second step leak an initialized but unpublished object until devres cleanup.
- `counter_add()` builds sysfs before `cdev_device_add()`, so any sysfs construction failure aborts registration before the device is live; that is correct but broad failure fan-out from metadata issues.
- `counter_unregister()` nulls `ops` to synchronize with chrdev readers, so late driver callbacks must not assume the userspace side still exists.

## Test/Build Signals
- The file uses `subsys_initcall(counter_init)` and `module_exit(counter_exit)`, so it behaves like a core subsystem component rather than a leaf driver.
- Multiple exported GPL namespace symbols (`counter_priv`, `counter_alloc`, `counter_add`, `devm_counter_add`, etc.) show that this file is the primary ABI for Counter drivers.
- There are no local unit tests; the main build and runtime signals are successful bus registration, sysfs creation, and chrdev availability for downstream drivers.
