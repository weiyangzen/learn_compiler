# Research: sources/linux/drivers/misc/rpmb-core.c

## Purpose
Implements the kernel RPMB class, allowing storage drivers to register Replay Protected Memory Block devices and clients to find devices and route RPMB frames.

## Important APIs/Data Structures
Exports `rpmb_dev_get()`, `rpmb_dev_put()`, `rpmb_route_frames()`, `rpmb_dev_find_device()`, `rpmb_interface_register()`, `rpmb_interface_unregister()`, `rpmb_dev_register()`, and `rpmb_dev_unregister()`. Uses `struct class rpmb_class`, an `IDA` for `rpmbN` IDs, and `struct rpmb_dev`/`struct rpmb_descr` from `<linux/rpmb.h>`.

## Control Flow
Subsystem init registers the `rpmb` class and initializes the IDA. Device registration validates descriptor callbacks and device ID, copies the descriptor, allocates an ID, initializes `rdev->dev`, and registers it. Unregister removes the device and drops the reference. Route calls delegate frame transfer to the provider's `route_frames()` callback.

## Dependencies
Depends on device/class core, IDA allocation, exported symbols, RPMB public header definitions, and provider callbacks from storage drivers.

## Integration Points
Storage drivers register RPMB partitions with `rpmb_dev_register()`. Consumers find devices via class iteration or register class interfaces, then call `rpmb_route_frames()` for request/response exchange.

## Risks
Providers must keep the parent device and route callback valid until unregister. `rpmb_route_frames()` validates non-empty buffers but trusts request/response framing semantics to caller/provider layers.

## Test/Build Signals
Build should export RPMB class symbols. Runtime tests should register/unregister dummy devices, verify `/sys/class/rpmb/rpmbN`, class-interface callbacks, device matching, reference counting, and frame routing error propagation.
