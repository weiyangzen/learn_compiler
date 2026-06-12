# Research: sources/linux/include/linux/sunrpc/xprtmultipath.h

## Purpose
Declares the RPC client transport switch and iterator abstractions used for multipath, trunking, and round-robin transport selection.

## Important APIs/data structures
`struct rpc_xprt_switch`, `rpc_xprt_iter`, and `rpc_xprt_iter_ops` are central. APIs allocate/get/put switches, add/remove transports, set round-robin iteration, initialize list/all/offline iterators, exchange switches, fetch current/next transports, test addresses, and clean up IDs.

## Control flow
A client owns a transport switch containing one or more transports. Iterators select transports according to their ops, can rewind or advance, and can atomically exchange the switch when client transport topology changes.

## Dependencies
Depends on spinlocks, krefs, atomics, RCU, lists, net namespaces, socket addresses, and `struct rpc_xprt` from transport code.

## Integration points
Used by `rpc_clnt` transport selection, pNFS/NFS trunking, failover, and sysfs exposure of transport switches.

## Risks
RCU switch exchange and transport list mutation must preserve references. Active/unique-destination counts affect selection and failover behavior.

## Test/build signals
Multipath mount tests, transport add/remove, offline/online transitions, round-robin selection, address duplicate detection, and RCU/refcount diagnostics are useful signals.
