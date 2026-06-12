# Research: sources/linux/drivers/dca/dca-sysfs.c

## Purpose

This file provides the sysfs/class-device presentation layer for the DCA subsystem. It creates a `dca` class, allocates provider ids, exposes provider devices, and creates per-requester child devices for registered DCA clients.

## Important APIs/Data Structures

- `dca_sysfs_add_provider()` and `dca_sysfs_remove_provider()` manage provider-visible class devices and the provider id allocator.
- `dca_sysfs_add_req()` and `dca_sysfs_remove_req()` create or remove requester child devices.
- `dca_sysfs_init()` and `dca_sysfs_exit()` manage the `dca` class and the provider `idr`.

## Control Flow

- During subsystem initialization, `dca_sysfs_init()` initializes the `idr`, spinlock, and `dca` class.
- When `dca-core.c` registers a provider, `dca_sysfs_add_provider()` allocates a provider id, creates a class device named `dca<id>`, and stores the resulting class device on the provider object.
- When requesters are added or removed, the matching `requester<nr>` class devices are created or destroyed under the provider’s class device.
- On exit, the class is unregistered and the id allocator is destroyed.

## Dependencies

- Class-device infrastructure, `idr`, spinlocks, and the public DCA structures from `<linux/dca.h>`.

## Integration Points

- Called exclusively from `dca-core.c`.
- Exposes the only userspace-visible representation of DCA providers and requesters.

## Risks

- The requester naming uses a static monotonic `req_count`, so names are stable only in insertion order, not per-provider slot identity.
- Provider-id allocation and class-device creation must stay synchronized; cleanup on partial failure is essential to avoid leaked ids.

## Test/Build Signals

- Build signal: the DCA core should link against these helper functions whenever `CONFIG_DCA` is enabled.
- Runtime signal: visible `/sys/class/dca/dca*` provider devices and `requester*` children validate the sysfs layer.

