# Research: sources/linux/include/net/rps.h

## Purpose
Declares Receive Packet Steering and Receive Flow Steering maps, per-flow tables, static keys, and inline socket-flow recording helpers.

## Important APIs/Data Structures
`struct rps_map`, `struct rps_dev_flow`, `struct rps_sock_flow_table`, `rps_record_sock_flow`, socket record/delete helpers, `rfs_is_needed`, and softnet input queue head/tail helpers.

Source inventory: 4 structs, 0 enums, 0 callback typedefs, 3 macros, and 13 function declarations or inline helpers. Representative structs: `rps_map`, `rcu_head`, `rps_dev_flow`, `rps_sock_flow_table`. Representative enums: none found in this header. Representative macros: `RPS_MAP_SIZE`, `RPS_NO_FILTER`, `RPS_NO_CPU`. Representative functions/helpers: `rps_record_sock_flow`, `_sock_rps_record_flow_hash`, `_sock_rps_record_flow`, `_sock_rps_delete_flow`, `rfs_is_needed`, `static_branch_unlikely`, `sock_rps_record_flow_hash`, `sock_rps_record_flow`, `sock_rps_delete_flow`, `rps_input_queue_tail_incr`, plus 3 more.

## Control Flow
When static keys indicate RPS/RFS use, sockets record flow hashes into RPS tables, delete entries when sockets close, and softnet queue counters update as packets are steered to CPU queues.

## Dependencies
The header includes `<linux/types.h>`, `<linux/static_key.h>`, `<net/sock.h>`, `<net/hotdata.h>`, `<net/rps-types.h>`. Its include guard is `_NET_RPS_H`. Conditional build behavior is present through `CONFIG_`, `#ifdef`.

## Integration Points
Used by network receive path, socket flow tracking, per-CPU softnet data, and RPS/RFS sysctl or device configuration.

## Risks
Static-key disabled paths must stay cheap. Table pointer tagging, CPU IDs, queue counters, and memory barriers around socket flow updates affect packet ordering and CPU selection.

## Test/Build Signals
Useful signals are successful compilation of translation units that include `sources/linux/include/net/rps.h`, sparse or compiler warnings around the inline helpers and packed structures, and subsystem-specific build coverage for any config-gated branches. For ABI-style headers, additional confidence comes from netlink, packet-format, or driver tests that exercise the declared constants and structures without changing their numeric values or layout.
