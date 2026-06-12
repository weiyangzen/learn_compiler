# Research: sources/linux/net/rxrpc/net_ns.c

## Purpose
This file initializes and tears down RxRPC per-network-namespace state. It owns namespace-level lists, hash tables, timers, work items, proc entries, and random epoch generation.

## Important APIs and Data Structures
The key data structure is `struct rxrpc_net`, addressed through `rxrpc_net(net)` and registered with `struct pernet_operations rxrpc_net_ops`. Important functions are `rxrpc_init_net()`, `rxrpc_exit_net()`, `rxrpc_service_conn_reap_timeout()`, and `rxrpc_peer_keepalive_timeout()`. It also defines the namespace id `rxrpc_net_id`.

## Control Flow
Namespace initialization marks the namespace live, generates an epoch with `RXRPC_RANDOM_EPOCH`, initializes call/connection/bundle/service/local/peer containers, installs service-connection and peer-keepalive timers/work items, then creates `/proc/net/rxrpc` entries for calls, connections, bundles, peers, locals, and stats. Exit marks the namespace not live, stops keepalive activity, destroys all calls, connections, peers, and locals, and removes proc entries.

## Dependencies
This file depends on Linux pernet infrastructure, procfs helpers, timers, workqueues, random-number generation, RxRPC cleanup functions, peer keepalive worker, service connection reaper, and seq/proc operations implemented in `proc.c`.

## Integration Points
All RxRPC local endpoints, peers, calls, and connections hang off the namespace object initialized here. The proc tree created here is the main runtime observability surface. Timers queue work into RxRPC workqueues for connection reaping and peer keepalive dispatch.

## Risks
Teardown order matters: live flags and timer cancellation must prevent workers from rearming timers while objects are being destroyed. Proc creation failures abort namespace initialization. Destroy functions expect earlier shutdown to quiesce users; leaks are reported or asserted in lower-level destroy paths.

## Test and Build Signals
Build signals are `CONFIG_AF_RXRPC` and procfs/pernet compilation. Runtime checks include net namespace create/destroy cycles, `/proc/net/rxrpc` directory presence, service reaper timer behavior, peer keepalive timer behavior, absence of leaked calls/connections/peers/locals on namespace exit, and stable random epochs in generated packet headers.
