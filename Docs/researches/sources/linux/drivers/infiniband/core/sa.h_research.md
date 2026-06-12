# Research: sources/linux/drivers/infiniband/core/sa.h

## Purpose

`sa.h` is the private Subnet Administration header for RDMA core. It provides SA client reference helpers, exposes multicast member query entry points used by multicast handling, and declares SA multicast subsystem initialization and cleanup.

## Important APIs/Data Structures

- `ib_sa_client_get()` increments `client->users`.
- `ib_sa_client_put()` decrements `client->users` and completes `client->comp` at zero.
- `ib_sa_mcmember_rec_query()` starts multicast member record SA operations.
- `mcast_init()` and `mcast_cleanup()` initialize and tear down multicast support.
- `struct ib_sa_client`, `struct ib_sa_query`, and SA record types come from `<rdma/ib_sa.h>`.

## Control Flow

The inline client helpers implement a simple reference protocol: registration starts with one user, query submission takes another reference, query completion drops it, and unregister drops the initial reference then waits for completion. The multicast query prototype mirrors the implementation in `sa_query.c`, accepting method, record, component mask, timeout, callback, context, and returned query pointer.

## Dependencies

- Public SA definitions from `<rdma/ib_sa.h>`.
- Atomic counters and completions embedded in `struct ib_sa_client`.
- Multicast implementation files that provide `mcast_init()` and `mcast_cleanup()`.

## Integration Points

`sa_query.c` includes this header to manage client lifetimes and call multicast initialization. RDMA multicast code uses the member-record query API declared here to join, leave, or inspect multicast groups through the SA.

## Risks

- Client unregister depends on every outstanding query dropping its reference; missing `ib_sa_client_put()` can block indefinitely.
- The inline helpers do not validate initialization, so clients must call the public registration setup before query use.
- Query callbacks can run asynchronously after submission, making caller-owned context lifetime an external contract.

## Test/Build Signals

- Build signals come from `sa_query.c` and multicast code matching the declared prototype.
- Runtime signals include successful `ib_sa_unregister_client()` completion after all queries finish or cancel.
- Multicast join/leave tests exercise the member-record query path declared here.
