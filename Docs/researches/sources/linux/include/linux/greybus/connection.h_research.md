# Research: sources/linux/include/linux/greybus/connection.h

## Purpose
This header defines Greybus connections, the communication links between AP and interface CPorts used by Greybus operations.

## Important APIs/Data Structures
`struct gb_connection` stores host/interface/bundle pointers, CPort IDs, kref, list links, request handler, flags, mutex/spinlock, state, operation list, workqueue, operation cycle counter, private data, and mode-switch state. Flags describe CSD, flow-control disable, offload, control, and priority properties. States cover disabled, TX-enabled, enabled, and disconnecting.

## Control Flow
Connections are created as static, control, bundle CPort, flagged, or offloaded connections. They are enabled, optionally TX-enabled first, receive messages via `greybus_data_rcvd()` and `gb_connection_recv()`, then disabled or destroyed. Mode-switch helpers mark transition windows.

## Dependencies
The header depends on bits, lists, kfifo, krefs, mutex/spinlock definitions through users, workqueues, host devices, bundles, interfaces, and operations.

## Integration Points
Operations run over connections, SVC creates routes for them, host drivers send/receive CPort data, and protocol drivers attach private data through get/set helpers.

## Risks
State transitions are concurrent and protected by both mutex and spinlock. Offloaded connections may not have normal operation handling. Flow-control and CSD flags invert semantics, so mismatches with remote CPort setup can break transport.

## Test/Build Signals
Build signals include Greybus core and protocol driver users. Runtime signals include successful connection enable/disable, incoming request dispatch, operation list cleanup on disconnect, latency tag toggles, and forced disable behavior during errors.
