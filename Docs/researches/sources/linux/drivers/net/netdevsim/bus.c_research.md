# Research: sources/linux/drivers/net/netdevsim/bus.c

## Purpose
Synthetic bus implementation for netdevsim. It exposes sysfs controls to create/delete simulated devices, manage ports and VFs, and link two netdevsim netdevices as peers.

## Important APIs/Data Structures
Global state includes an IDA for bus device IDs, a list of `struct nsim_bus_dev`, a bus-enable flag, a refcount/completion pair for teardown, and the `struct bus_type nsim_bus`. Bus device attributes include `sriov_numvfs`, `new_port`, and `del_port`. Bus attributes include `new_device`, `del_device`, `link_device`, and `unlink_device`.

## Control Flow
`nsim_bus_init()` registers the bus and driver, initializes the device refcount, and enables sysfs operations. `new_device` parses `id [port_count] [num_queues]`, creates a `struct nsim_bus_dev`, registers the device, marks it initialized, and links it into the global list. Bus probe calls `nsim_drv_probe()`; remove calls `nsim_drv_remove()`. Device attributes call into `nsim_drv_configure_vfs()`, `nsim_drv_port_add()`, and `nsim_drv_port_del()`. Link operations resolve netns file descriptors and ifindexes under RTNL, validate both endpoints are netdevsim devices, set reciprocal RCU peer pointers, and update carrier; unlink clears peers, turns carrier off, synchronizes RCU, and wakes queues. Exit disables new operations, unregisters all devices, waits for releases, then unregisters driver and bus.

## Dependencies
The file depends on driver core bus/device APIs, sysfs attribute helpers, IDA allocation, refcounts/completions, RTNL and network namespace lookup, RCU peer pointers, Ethernet address validation, and netdevsim driver functions from `netdevsim.h`.

## Integration Points
It is the user-facing creation path for netdevsim instances. `dev.c` owns actual devlink/netdevice construction behind `nsim_drv_probe()` and related port/VF functions. `netdev.c` uses the peer pointers established here for simulated packet delivery/link behavior.

## Risks
Sysfs input parsing is strict and returns kernel errors directly to userspace. Lifetime safety depends on the init and bus-enable release/acquire flags plus the refcounted release path. Link/unlink operations must hold RTNL and handle cross-netns references correctly. Peering refuses already-linked devices and self-links, so tests must unlink before relinking.

## Test/Build Signals
Runtime signals include `/sys/bus/netdevsim/new_device`, `/sys/bus/netdevsim/del_device`, per-device `new_port`, `del_port`, `sriov_numvfs`, and successful creation of netdevsim devices. Link tests should observe carrier on when both peers are running and carrier off plus queue wakeups after unlink. Module unload should wait for all simulated bus devices to release.
