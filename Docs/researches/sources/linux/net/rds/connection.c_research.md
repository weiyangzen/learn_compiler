# Research: sources/linux/net/rds/connection.c

## Purpose
Owns RDS connection objects, connection path state, connection hashing, lifecycle, reconnect/drop operations, and connection/message info export.

## Important APIs/Data Structures
- `rds_conn_hash` stores `struct rds_connection` by local/foreign address, transport, TOS, net namespace, and device index.
- `struct rds_conn_path` is initialized with send/retrans queues, state, work items, waitqueue, locks, and sequence counters.
- `rds_conn_create()` and `rds_conn_create_outgoing()` allocate or find connections.
- `rds_conn_shutdown()`, `rds_conn_destroy()`, `rds_conn_path_drop()`, and `rds_conn_path_connect_if_down()` manage state transitions and work scheduling.
- Info walkers export connection, send-queue, and retransmit-queue state for IPv4 and IPv6.

## Control Flow
Connection creation first looks up an existing object under RCU. If absent, it allocates a connection and path array, initializes address/net/tos/device fields, obtains congestion maps, optionally selects loopback for local destinations, initializes per-path workers, and calls the transport `conn_alloc()` callback. It then takes the global connection lock to win or lose the race with another creator. Winners are added to the hash and congestion map list; losers free their transport/path allocation and return the existing connection.

Shutdown transitions an up/error/resetting path to disconnecting, waits for active transmit and receive refill to finish, calls transport shutdown, resets path state, moves back to down, and schedules reconnect if the connection remains hashed. Destroy removes the connection from the hash, synchronizes RCU, destroys each path and queued message, removes congestion mapping, frees paths and slab memory, and decrements the connection count.

## Dependencies
Depends on RDS transport callbacks, loopback transport selection, congestion maps, workqueues, RCU, IPv6 hash helpers, message refs, stats, and info subsystem.

## Integration Points
Called by send/connect code and transport connection managers, especially RDS/IB and RDS/TCP. Exports connection creation/drop/connect helpers to transport modules. Registers info callbacks during RDS core init.

## Risks
Race handling around duplicate connection creation is subtle because transport resources are allocated before final insertion. Passive loopback IB connections use a secondary `c_passive` path. Multipath support exists but info APIs report only the first path. Shutdown must avoid deadlocks with CM handlers by not holding the CM mutex across full teardown.

## Test/Build Signals
Build requires RDS core, loop transport, and info helpers. Runtime signals include concurrent connection creation, local loopback selection, transport `conn_alloc()` failure unwind, reconnect scheduling, drop from IRQ-like contexts, destroy on module unload, empty queue warnings, and IPv4/IPv6 connection info output.
