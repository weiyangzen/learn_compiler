# Research: sources/linux/drivers/w1/w1_int.c

## Purpose
`w1_int.c` implements master-device allocation, registration, and removal for the w1 subsystem. It turns hardware-provided `struct w1_bus_master` callback tables into full `struct w1_master` devices with sysfs attributes, search threads, netlink events, and slave lists.

## Important APIs/data structures
- Module parameters `search_count` and `enable_pullup`: defaults for newly added masters.
- `w1_alloc_dev()`: allocates and initializes a `struct w1_master` plus embedded bus-master storage.
- `w1_add_master_device()`: exported master registration API for hardware drivers.
- `__w1_remove_master_device()` and `w1_remove_master_device()`: teardown paths.
- `w1_max_slave_count` and `w1_max_slave_ttl`: default search bounds imported from `w1.c`.

## Control flow
- `w1_add_master_device()` validates that the hardware callback set can support 1-Wire operations, picks a free master id under `w1_mlock`, allocates/registers the master device, creates master sysfs attributes, copies the bus-master callbacks, starts the per-master `w1_process` kthread, adds the master to `w1_masters`, and sends a netlink add event.
- `w1_alloc_dev()` initializes lists, mutexes, refcount, default search/pullup settings, device name, and embedded copied device object.
- `w1_remove_master_device()` finds the registered master whose `bus_master->data` matches the caller’s bus-master data, then calls `__w1_remove_master_device()`.
- Teardown removes the master from the global list, aborts search, stops the kthread, detaches all slaves, destroys attributes, waits for references to drain while processing async callbacks, sends netlink remove, and unregisters the device.

## Dependencies
- Internal declarations and globals from `w1_internal.h`.
- Search thread implementation `w1_process()` from `w1.c`.
- Master attributes from `w1_create_master_attributes()` / `w1_destroy_master_attributes()`.
- Netlink message support.
- Device core, kthread, list, mutex, atomic, and export APIs.

## Integration points
- Hardware master drivers such as `w1-gpio.c` and `w1-uart.c` call `w1_add_master_device()` and `w1_remove_master_device()`.
- The w1 core search and slave attach logic operates on `struct w1_master` objects created here.
- Userspace observes master add/remove through sysfs and netlink.

## Risks
- Callback validation must remain aligned with `w1_io.c` fallback behavior; accepting an incomplete callback set would break wire operations.
- `w1_remove_master_device()` matches by `bus_master->data`, so drivers must keep that pointer stable and unique.
- Removal waits for refcounts and processes async callbacks; callbacks that fail to delete themselves can block teardown.
- The master device copies a template `struct device`; future device-core changes could make shallow copying risky.

## Test/build signals
- Exported symbols: `w1_add_master_device` and `w1_remove_master_device`.
- Runtime devices named `w1_bus_master%u`.
- Kthread name matches the master name.
- Netlink messages `W1_MASTER_ADD` and `W1_MASTER_REMOVE` are sent on lifecycle transitions.
