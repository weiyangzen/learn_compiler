# Research: sources/linux/drivers/greybus/connection.c

## Purpose

This file implements Greybus connection lifecycle management. A connection represents the bidirectional link between a host-device CPort and an interface CPort, owns in-flight operations, coordinates SVC/control protocol setup and teardown, and exposes enable/disable APIs to Greybus protocol drivers.

## Important APIs/Data Structures

- Global `gb_connections_lock` protects host-device connection lists, and `gb_connection_mutex` serializes create/destroy.
- `_gb_connection_create()` is the common constructor for static, control, normal, flagged, and offloaded connections.
- Public constructors include `gb_connection_create_static()`, `gb_connection_create_control()`, `gb_connection_create()`, `gb_connection_create_flags()`, and `gb_connection_create_offloaded()`.
- Enable/disable APIs include `gb_connection_enable()`, `gb_connection_enable_tx()`, `gb_connection_disable_rx()`, `gb_connection_disable()`, and `gb_connection_disable_forced()`.
- Teardown and utility APIs include `gb_connection_destroy()`, latency tag enable/disable, and mode-switch prepare/complete.
- Internal helpers wrap host-driver CPort operations, SVC connection create/destroy, control connected/disconnecting/disconnected messages, shutdown phases, and operation cancellation.

## Control Flow

- Creation checks duplicate interface CPort use, allocates a host CPort, allocates/initializes the connection, creates an ordered workqueue, initializes reference counting, names it, and links it into host and bundle lists.
- Incoming host data calls `greybus_data_rcvd()`, finds the connection by host CPort under lock, receives data through `gb_connection_recv()`, then drops the reference.
- Enabling a disabled connection enables the host CPort, asks SVC to create the route, marks the host CPort connected, transitions state to TX-only or fully enabled, and notifies the interface control protocol.
- Error unwind during enable performs disconnecting notification, shutdown phases, quiesce, disconnected notification, SVC destroy, CPort clear, and CPort disable.
- Normal disable transitions to disconnecting, cancels operations, flushes, sends disconnecting and two shutdown phases around host quiesce, sends disconnected, disables routing/CPort unless mode switching defers it.
- Forced disable skips remote protocol communication and tears down local/SVC state directly.
- Destroy requires a disabled connection, unlinks it, destroys its workqueue, releases the host CPort, and drops the final reference.

## Dependencies

- Greybus host-device driver callbacks for CPort allocation, enable, disable, connected, flush, quiesce, clear, shutdown, and latency tags.
- Greybus SVC APIs create and destroy AP-to-interface routes.
- Greybus control APIs inform the remote interface about CPort lifecycle.
- Greybus operation APIs create, send, receive, cancel, and reference operations.
- Linux krefs, spinlocks, mutexes, workqueues, lists, and tracepoints.

## Integration Points

- Protocol drivers call connection constructors and enable/disable APIs around their bundle devices.
- Host-controller drivers call `greybus_data_rcvd()` when data arrives.
- Bundle runtime PM disables/enables all bundle connections through these APIs.
- Control connections are special-cased to support interface management and mode switching.

## Risks

- State transitions are split between `connection->mutex` and `connection->lock`; lock ordering must remain consistent.
- Operation cancellation deliberately drops the spinlock while canceling referenced operations; reference correctness is essential.
- Enable error unwind is complex and must mirror normal disable closely to avoid leaked SVC routes or enabled CPorts.
- Mode-switch paths defer parts of control-connection teardown and require later completion.
- Offloaded connections depend on host-driver shutdown support or silently skip shutdown when unavailable.

## Test/Build Signals

- Greybus core build validates all callback and exported symbol signatures.
- Runtime tracepoints expose create, get/put, enable, disable, destroy, and release events.
- Integration tests should cover normal enable/disable, enable failure unwind, forced disable after disconnect, TX-only control connections, offloaded shutdown, and mode switch.
- Host data for a nonexistent CPort logs a dropped-packet error, useful for route/lifecycle bugs.
