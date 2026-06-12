# Research: sources/linux/net/sunrpc/xprtrdma/ib_client.c

## Purpose
`ib_client.c` registers RPC/RDMA as an RDMA core `ib_client` and provides per-IB-device removal notifications to RPC/RDMA transports. It lets transports register notification objects that are called when their underlying RDMA device is being removed, and it waits for registrants to unregister before completing device removal.

## Important APIs/data structures
- `struct rpcrdma_device` stores a kref, removal flags, `struct ib_device *`, xarray of notification objects, and a completion.
- `rpcrdma_rn_register()` registers a `struct rpcrdma_notification` and callback for a device.
- `rpcrdma_rn_unregister()` removes a notification and drops the per-device kref.
- `rpcrdma_ib_client_register()` and `rpcrdma_ib_client_unregister()` register/unregister the `ib_client`.
- `rpcrdma_add_one()` allocates per-device private state for each RDMA device.
- `rpcrdma_remove_one()` marks the device removing, invokes all registered callbacks, waits for outstanding registrants, destroys the xarray, and frees state.
- `RPCRDMA_RD_F_REMOVING` prevents new registrations during removal.

## Control flow
- Module init calls `rpcrdma_ib_client_register()`, which registers `rpcrdma_ib_client` with RDMA core.
- For each inserted RDMA device, `rpcrdma_add_one()` allocates and initializes `rpcrdma_device`, attaches it to the device via `ib_set_client_data()`, and initializes the notification xarray.
- Transports call `rpcrdma_rn_register()` with their device and notification object. The function rejects missing/removing devices, allocates an xarray index, increments the device kref, stores the callback, and traces registration.
- Transports call `rpcrdma_rn_unregister()` to erase their xarray entry and drop the kref.
- On device removal, `rpcrdma_remove_one()` sets the removing flag, iterates all registered notifications and invokes `rn_done`, then waits for all registrants to unregister before destroying the per-device object.
- Module exit unregisters the `ib_client`, triggering RDMA core removal callbacks as needed.

## Dependencies
- RDMA core `ib_client`, `ib_register_client()`, `ib_unregister_client()`, `ib_get_client_data()`, and `ib_set_client_data()`.
- Linux xarray for notification indexing, kref/refcount for lifetime, and completion for removal synchronization.
- RPC/RDMA notification structures from `linux/sunrpc/rdma_rn.h` and transport internals from `xprt_rdma.h`.
- Tracepoints from `trace/events/rpcrdma.h`.

## Integration points
- `module.c` initializes this client before svc_rdma and xprt_rdma so device notifications are available before transports bind hardware resources.
- RPC/RDMA transport instances use registration to learn about device removal and divest hardware resources before RDMA core completes removal.
- Removal callbacks are a synchronization bridge between RDMA device lifecycle and SunRPC transport teardown.

## Risks
- `rpcrdma_remove_one()` invokes callbacks while iterating the xarray; callbacks must not corrupt iteration assumptions and must eventually unregister.
- If a registrant fails to unregister after its removal callback, device removal waits indefinitely on `rd_done`.
- Registrations racing with removal are rejected via `RPCRDMA_RD_F_REMOVING`, but callers must handle `-ENETUNREACH`.
- `xa_alloc()` failure is collapsed to `-ENOMEM`; callers do not get detailed xarray failure reasons.

## Test/build signals
- Build requires RDMA core and xarray APIs.
- Runtime tests should register multiple notifications per device, unregister before removal, unregister after callback, and attempt registration during removal.
- Tracepoints should show add, register, unregister, remove, wait-on, completion, and remove-done events in a coherent order.
