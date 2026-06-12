# Research: sources/linux/include/linux/sunrpc/rdma_rn.h

## Purpose
Declares RPC/RDMA removal-notification registration used to learn when an RDMA device is being removed.

## Important APIs/data structures
`struct rpcrdma_notification` stores a completion and `rn_done` flag. APIs register/unregister a notification with an `ib_device` and register/unregister the shared RPC/RDMA IB client.

## Control flow
RPC/RDMA code registers a notification object for an RDMA device, waits for completion during removal paths, and unregisters when the transport no longer needs callbacks.

## Dependencies
Depends on completions and RDMA core `ib_device` declarations.

## Integration points
Shared by client and server RPC/RDMA transports to coordinate device teardown with outstanding transport state.

## Risks
Removal and unregister ordering can deadlock or race with transport destruction if completions are not signaled exactly once. Device references must outlive notification use.

## Test/build signals
RPC/RDMA build coverage, RDMA device hot-unplug tests, module unload tests, and absence of stuck completion waits are useful signals.
