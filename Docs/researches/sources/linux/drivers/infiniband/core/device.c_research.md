# Research: sources/linux/drivers/infiniband/core/device.c

## Purpose

`device.c` is the central RDMA/InfiniBand core device registry. It allocates and initializes `struct ib_device`, assigns names and indexes, registers devices with the Linux driver model, connects devices to RDMA clients, handles unregister ordering, tracks network namespace visibility, associates RDMA ports with `net_device` objects, dispatches device events, and initializes/tears down the core RDMA module services.

## Important APIs/Data Structures

- Global registries use xarrays: `devices` marked by `DEVICE_REGISTERED` and `DEVICE_GID_UPDATES`, `clients` marked by `CLIENT_REGISTERED`, and per-device `client_data` marked by `CLIENT_DATA_REGISTERED`.
- `devices_rwsem`, `clients_rwsem`, and `device->client_data_rwsem` serialize registration state and callback visibility. The file documents a two-stage register/unregister model where xarray membership and marks are distinct.
- Public device lifecycle APIs include `_ib_alloc_device()`, `ib_dealloc_device()`, `ib_register_device()`, `ib_unregister_device()`, `ib_unregister_device_and_put()`, and `ib_unregister_device_queued()`.
- Client APIs include `ib_register_client()`, `ib_unregister_client()`, `ib_set_client_data()`, and `ib_get_client_nl_info()`.
- Query and modification wrappers include `ib_query_port()`, `ib_query_pkey()`, `ib_modify_device()`, `ib_modify_port()`, `ib_find_gid()`, `ib_find_pkey()`, and `ib_get_device_fw_str()`.
- Netdev integration is centered on `struct ib_port_data`, `ndev_hash`, `ib_device_set_netdev()`, `ib_device_get_netdev()`, `ib_device_get_by_netdev()`, `ib_query_netdev_port()`, and RoCE enumeration helpers.
- Namespace handling uses `rdma_dev_net_id`, `rdma_nets`, `rdma_dev_net_ops`, `rdma_dev_access_netns()`, and `ib_device_set_netns_put()`.
- `ib_set_device_ops()` merges a driver's `struct ib_device_ops` into the device, including provider verbs, iWARP hooks, resource tracker fillers, mmap hooks, and object size declarations.

## Control Flow

Device allocation starts in `_ib_alloc_device()`: it validates size, allocates zeroed memory, initializes restrack, core device state, locks, xarrays, completions, work items, CQ pools, cache lock, default uverbs command mask, and subdevice lists. `ib_register_device()` then assigns a unique name/index, calls mandatory operation checks, builds port immutable data, queries device attributes, initializes caches, sysfs attributes, rdmacg, counters, and driver model state, then calls `enable_device_and_get()`.

`enable_device_and_get()` establishes the live reference model by setting the device refcount to two, marking the xarray entry registered, optionally invoking `ops.enable_driver`, calling each registered client's add callback in registration order, and adding compatibility devices. Unregistration reverses this through `__ib_unregister_device()` and `disable_device()`: subdevices are removed, the registered mark is cleared, client contexts are removed in reverse client-id order, CQ pools are cleaned, the registration reference is released, unregistration completion is waited on, and compatibility devices are removed.

Client registration is similarly two-stage. `ib_register_client()` assigns an increasing client id, marks the client registered, and adds context to every already registered device. `ib_unregister_client()` clears the registered mark, removes client contexts from all devices without holding callback-hostile global locks, waits for the client `uses` reference completion, and erases the client id.

Port queries route iWARP ports through `iw_query_port()`, which derives link state from the associated `net_device` before calling the provider's query operation. InfiniBand and RoCE ports use `__ib_query_port()`, with subnet-prefix fill-in from the cache for IB link-layer ports.

Module initialization in `ib_core_init()` creates workqueues, registers the IB class, initializes RDMA netlink, address resolution, MAD, SA, LSM notifier, per-net operations, nldev, link-service netlink callbacks, RoCE GID management, and the netdevice notifier. Cleanup unwinds these in reverse and warns if client or device registries are not empty.

## Dependencies

This file depends on Linux device-model, netdevice, namespace, notifier, security, xarray, RCU hash, and workqueue facilities. RDMA dependencies include `rdma_netlink`, address resolution, cache, counters, cgroups, nldev, MAD/SA, RoCE GID management, and core private helpers from `core_priv.h` and `restrack.h`. It relies heavily on provider-supplied `ib_device_ops` callbacks.

## Integration Points

- Low-level RDMA drivers allocate with `_ib_alloc_device()`, set operations with `ib_set_device_ops()`, and expose devices with `ib_register_device()`.
- Upper-layer protocols and subsystems register as `struct ib_client` and receive add/remove callbacks tied to live devices.
- Userspace visibility is integrated through sysfs `ib_class`, uevents, RDMA netlink registration events, nldev enumeration, and compatibility devices.
- Netdev and RoCE paths integrate through `ib_device_set_netdev()`, the `ndev_hash`, GID-update marks, netdevice notifier events, and RDMA netlink netdev attach/detach/rename notifications.
- LSM policy changes schedule `ib_policy_change_task()` to reprocess security-sensitive per-port P_Key/GID cache state.

## Risks

- The registration model relies on marks, xarray membership, and reference counts being updated in the intended order; mixing public APIs under incompatible locks can deadlock or expose partially registered objects.
- Client add/remove callbacks run outside exclusive global locks by design, so callback implementations must not assume global serialization beyond their documented context.
- `ib_device_get_netdev()` may call a legacy provider `get_netdev()` or use stored RCU pointers; callers must always drop returned netdev references when non-NULL.
- Namespace mode is a module parameter and affects capability checks and device visibility; code assuming shared namespace semantics may be wrong when exclusive mode is active.
- Netdevice notifier handling intentionally skips LAG master/port link events, leaving those to drivers that support bonding.
- Error paths in `ib_register_device()` temporarily replace `ops.dealloc_driver` with a sentinel to avoid ownership confusion during parallel unregister.

## Test/Build Signals

- Compile coverage depends on RDMA core, netlink, MAD, SA, RoCE GID management, namespace, LSM, and optional `CONFIG_INFINIBAND_VIRT_DMA`.
- Useful runtime signals include successful `fs_initcall(ib_core_init)`, creation of IB workqueues and class, `RDMA_REGISTER_EVENT` notifications, stable client add/remove ordering, and lack of final cleanup warnings for non-empty `clients` or `devices`.
- Netdev tests should exercise attach, detach, rename, link-state change, and RoCE GID update paths.
- Device lifecycle tests should include registration failure injection at cache, sysfs, driver model, enable, and client-add stages.
