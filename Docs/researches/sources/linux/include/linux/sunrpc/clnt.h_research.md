# Research: sources/linux/include/linux/sunrpc/clnt.h

## Purpose
Declares the high-level SUNRPC client object, RPC program/procedure metadata, client creation arguments, and synchronous/asynchronous call entry points.

## Important APIs/data structures
`struct rpc_clnt`, `rpc_program`, `rpc_version`, `rpc_procinfo`, `rpc_create_args`, and `rpc_add_xprt_test` define client state and program tables. APIs cover client creation, cloning, shutdown, rpcbind registration, port lookup, call start/sync/async/null, reply page setup, payload/address queries, transport switching, trunking, and connection management.

## Control flow
Callers create or clone an `rpc_clnt`, select a procedure from program metadata, prepare arguments and reply buffers, run an `rpc_task`, bind/connect through transports as needed, encode/decode via procedure XDR callbacks, then release the task, transport, and client references.

## Dependencies
Depends on sockets, RPC scheduler, transports, auth, stats, metrics, timers, XDR, rpc_pipefs, paths, IPv6 helpers, and multipath transport switching.

## Integration points
Used by NFS, lockd, rpcbind clients, pNFS/multipath transports, sysfs/debugfs client exposure, and backchannel setup.

## Risks
Reference ownership across cloned clients, auth handles, transports, and tasks is subtle. Flags alter retry, autobind, timeout, connection, and net-unreachable semantics. Procedure XDR sizes must match actual encoders.

## Test/build signals
NFS/lockd client builds, sync and async call tests, rpcbind getport behavior, transport failover/trunking tests, metrics/procfs output, and refcount leak checks are relevant.
