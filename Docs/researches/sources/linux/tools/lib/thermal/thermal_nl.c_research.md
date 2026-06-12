# Research: sources/linux/tools/lib/thermal/thermal_nl.c

## Purpose
Implements low-level libnl connection, send/receive, multicast lookup, subscription, and disconnection helpers for libthermal.

## Important APIs/Data Structures
Public functions are `nl_send_msg()`, `nl_thermal_connect()`, `nl_thermal_disconnect()`, `nl_subscribe_thermal()`, and `nl_unsubscribe_thermal()`. Static thread-local `err` and `done` coordinate receive loops.

## Control Flow
Connect allocates callbacks/socket, connects generic netlink, and installs error/finish/ack/seq handlers. `nl_send_msg()` sends a message, installs a valid receive handler, then loops receiving until `err` or `done`. Multicast helpers query `nlctrl` for a group id, then add or drop membership.

## Dependencies
Uses `<thermal.h>`, `thermal_nl.h`, and libnl generic-netlink/control APIs.

## Integration Points
Shared transport layer for command, event, and sampling modules.

## Risks
`nl_thermal_connect()` returns `THERMAL_ERROR` without freeing resources if callback setup fails after socket connection. Thread-local `err`/`done` help concurrency but callbacks and sockets still require disciplined per-thread use. `nl_send_msg()` can loop indefinitely if neither done nor error is signaled.

## Test/Build Signals
Mock libnl to cover allocation/connect/callback failures, ack/error/finish handling, multicast group lookup success/failure, and send/receive handler dispatch.
