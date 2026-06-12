# Research: sources/linux/include/linux/sunrpc/svc_xprt.h

## Purpose
Declares the generic server transport abstraction, transport classes/ops, transport state flags, address helpers, and service transport lifecycle APIs.

## Important APIs/data structures
`struct svc_xprt_ops`, `svc_xprt_class`, `svc_xpt_user`, and `svc_xprt` are central. APIs register classes, initialize/create/destroy transports, enqueue/receive/close transports, manage refs, find listeners/transports, handle deferred close, register free callbacks, and format addresses.

## Control flow
A transport class registers ops. Services create listener or connected transports, enqueue ready transports into pools, call receive/send/result-payload ops for requests, track temp/permanent lists and peer validity, notify users on teardown, and close/free transports through class hooks.

## Dependencies
Depends on `svc.h`, modules, krefs, mutexes, spinlocks, lightweight queues, socket address types, net namespaces, credentials, and optional backchannel transport state.

## Integration points
Implemented by socket and RDMA server transports; consumed by service pooling, auth cache, NFSD/lockd, and backchannel setup.

## Risks
Transport flags and reference counts govern teardown races. Temporary connection limits depend on `XPT_PEER_VALID`. Address length helpers `BUG()` on unsupported families, so callers must validate families.

## Test/build signals
Socket/RDMA service creation, listener lookup, temp connection aging, transport close races, address display tests, and lockdep around `xpt_lock`/`xpt_mutex` are relevant signals.
