# Research: sources/linux/drivers/net/phy/mii_timestamper.c

## Purpose

This file is a small registry for MII bus timestamping controllers. It lets a controller device register a `struct mii_timestamping_ctrl`, lets PHY/MAC-side code request a port-specific `struct mii_timestamper` by device-tree node and port number, and releases that timestamper when the consumer is done.

## Important APIs/Data Structures

- `register_mii_tstamp_controller()` allocates a `struct mii_timestamping_desc`, stores the controller device and operations, and appends it to the global controller list.
- `unregister_mii_tstamp_controller()` removes the descriptor matching a device and frees it.
- `register_mii_timestamper()` looks up a controller by `device->of_node`, calls `ctrl->probe_channel(device, port)`, stores `mii_ts->device`, and takes a device reference.
- `unregister_mii_timestamper()` calls `ctrl->release_channel()` and drops the device reference for dynamic timestampers.
- `mii_timestamping_devices` and `tstamping_devices_lock` serialize the global list.

## Control Flow

Controller drivers register first with `register_mii_tstamp_controller()`. A consumer later calls `register_mii_timestamper(node, port)`, the list is scanned under `tstamping_devices_lock`, and the matching controller's `probe_channel` callback returns the channel interface. Unregistration uses the stored `mii_ts->device` to find the same descriptor and invoke `release_channel`.

## Dependencies

The file depends on `<linux/mii_timestamper.h>`, kernel lists, mutexes, device references, device-tree nodes, allocation helpers, and the `struct mii_timestamping_ctrl` callback contract supplied by controller drivers.

## Integration Points

The exported symbols are used by timestamping controller drivers and consumers that need external MII timestamping channels. It deliberately ignores statically registered PHY timestampers whose `mii_ts->device` field is unset, which allows PHY drivers to expose `phydev->mii_ts` without going through this registry.

## Risks

The lookup key is the controller device-tree node, so incorrect DT wiring causes `-EPROBE_DEFER` rather than a direct configuration error. `probe_channel` runs while the registry mutex is held, so controller callbacks should avoid re-entering this registry or sleeping indefinitely. Forgetting to unregister a controller leaves stale descriptors; forgetting to unregister a dynamic timestamper leaks the controller device reference.

## Test/Build Signals

Build signal comes from compiling the exported registry functions with `CONFIG_NETWORK_PHY_TIMESTAMPING` users. Runtime signals are successful controller registration, a non-error `struct mii_timestamper` from `register_mii_timestamper()`, and balanced `probe_channel`/`release_channel` callbacks during device remove.
