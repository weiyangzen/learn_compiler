# Research: sources/linux/net/rds/rds_single_path.h

## Purpose
`rds_single_path.h` provides compatibility macros that map historical single-path `struct rds_connection` field names to `conn->c_path[0]` fields.

## Important APIs/Data Structures
The file defines macros such as `c_xmit_rm`, `c_lock`, `c_next_tx_seq`, `c_send_queue`, `c_next_rx_seq`, `c_transport_data`, `c_state`, work items, CM lock, waitqueue, and unacked counters as aliases for the first `struct rds_conn_path`.

## Control Flow
No executable control flow is present. The macros redirect field access at compile time, allowing non-multipath code to continue using connection-level names while operating on path index zero.

## Dependencies
The header assumes `struct rds_connection` has a `c_path` array whose first element is valid and has the aliased fields defined in `rds.h`.

## Integration Points
IB and loopback files include this header where code is written against legacy single-path member names. It bridges transport code with the multipath-aware connection model in `rds.h`.

## Risks
Macros hide the distinction between connection and path state, which can be dangerous for multipath-capable transports. Code using these aliases should only be used where path zero semantics are intended. Debugging can be harder because source-level field names do not appear as real struct members.

## Test/Build Signals
Build signals catch missing or renamed `struct rds_conn_path` fields. Runtime validation should include single-path IB and loopback traffic plus multipath configurations to ensure alias users do not accidentally operate on only path zero when all paths are required.
