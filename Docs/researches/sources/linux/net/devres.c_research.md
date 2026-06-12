# Research: sources/linux/net/devres.c

## Purpose
This file provides devres-managed helpers for network devices. It lets device drivers allocate Ethernet `net_device` objects and register them so that cleanup is automatically tied to the lifetime of a managing `struct device`.

## Important APIs and Data Structures
`struct net_device_devres` stores the managed `struct net_device *`. `devm_alloc_etherdev_mqs()` wraps `alloc_etherdev_mqs()` and registers a devres release action that calls `free_netdev()`. `devm_register_netdev()` wraps `register_netdev()` and registers a release action that calls `unregister_netdev()`.

The static release callbacks are `devm_free_netdev()` and `devm_unregister_netdev()`. `netdev_devres_match()` identifies whether a netdev was allocated by the same managing device.

## Control Flow
`devm_alloc_etherdev_mqs()` allocates a devres record, allocates the Ethernet netdev with requested private size and queue counts, stores the pointer, and adds the devres record to the managing device. On allocation failure it frees the partially allocated devres record.

`devm_register_netdev()` first verifies that the supplied netdev is already devres-managed by the same device. It allocates a second devres record, calls `register_netdev()`, stores the netdev pointer, and adds the unregister action to `ndev->dev.parent`. If registration fails, it releases the devres record and returns the registration error.

## Dependencies
The file depends on the driver core devres API, Ethernet netdev allocation helpers, and netdev registration/unregistration APIs from `<linux/netdevice.h>` and `<linux/etherdevice.h>`.

## Integration Points
Network drivers can use these helpers during probe to avoid hand-written cleanup on remove or probe failure. The helpers integrate with device detach ordering through devres and with the netdev core through normal `register_netdev()` and `unregister_netdev()` semantics.

## Risks
`devm_register_netdev()` requires the netdev to have been allocated through this managed path and by the same managing device; otherwise it warns and returns `-EINVAL`. Cleanup ordering relies on the parent device relationship used when adding the unregister devres record. Mixing manual `free_netdev()` or `unregister_netdev()` with devres-managed cleanup would risk double cleanup.

## Test and Build Signals
Build coverage comes from networking drivers that call `devm_alloc_etherdev_mqs()` or `devm_register_netdev()`. Runtime signals include successful probe/remove cycles with no leaked netdevs, no WARN from the managed-allocation check, and clean driver unload paths.
