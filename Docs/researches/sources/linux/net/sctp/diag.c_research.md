# Research: sources/linux/net/sctp/diag.c

## Purpose
`diag.c` implements SCTP socket monitoring through the inet sock_diag netlink interface. It dumps endpoint and association state, local and peer addresses, memory information, congestion label, timers, and `struct sctp_info` data for user-space diagnostic tools.

## Important APIs/Data Structures
`struct sctp_comm_param` carries dump context: skb, netlink callback, request, original nlmsghdr, and net-admin capability. `sctp_diag_handler` registers SCTP protocol support with inet diag.

Important functions include `inet_sctp_diag_fill()`, `inet_diag_msg_sctpasoc_fill()`, `inet_diag_msg_sctpladdrs_fill()`, `inet_diag_msg_sctpaddrs_fill()`, `sctp_sock_dump_one()`, `sctp_sock_dump()`, `sctp_sock_filter()`, `sctp_ep_dump()`, `sctp_diag_get_info()`, `sctp_diag_dump_one()`, and `sctp_diag_dump()`.

## Control Flow
Single-object lookup in `sctp_diag_dump_one()` converts the request source/destination fields into SCTP addresses and calls `sctp_transport_lookup_process()`, which eventually invokes `sctp_sock_dump_one()`. That callback checks the socket cookie, locks the socket, verifies the association still belongs to the endpoint, fills a new netlink reply with association data, and unicasts it.

Multi-dump in `sctp_diag_dump()` first traverses endpoints for listening sockets when requested, then traverses transports/associations for non-listen states. Callback arguments track traversal progress across netlink dump iterations. `inet_sctp_diag_fill()` writes the inet diag message, optional sock memory, optional SCTP info, local address array, optional congestion string, and peer address array.

## Dependencies
The file depends on inet diag and sock_diag core, SCTP endpoint/association/transport traversal helpers, socket locking, netlink attribute APIs, address structures, and SCTP info collection. It is built into `sctp_diag.o` when `CONFIG_INET_SCTP_DIAG` is enabled.

## Integration Points
The module registers `sctp_diag_handler` with `inet_diag_register()` and unregisters on exit. It integrates with SCTP transport hash traversal, endpoint traversal, `sctp_get_sctp_info()`, inet diag common attribute filling, netlink permissions, and module aliasing for `NETLINK_SOCK_DIAG` and SCTP.

## Risks
Dump traversal spans mutable endpoint/association/transport state, so locking and ownership checks are critical. Reply sizing in `inet_assoc_attr_size()` must remain sufficient for all requested attributes or dumps will fail with `-EMSGSIZE`. Address counts are collected before attribute reservation, so concurrent RCU changes could affect consistency. The code emits `"reno"` for association congestion reporting regardless of actual SCTP congestion-control internals.

## Test/Build Signals
Build signals include compiling `sctp_diag.o` with `CONFIG_INET_SCTP_DIAG`. Runtime validation should use `ss` or inet_diag netlink requests to dump listening endpoints and active associations, request `INET_DIAG_INFO` and `INET_DIAG_SKMEMINFO`, filter by family/ports/states/interface, verify local and peer address arrays for multihomed associations, and test module load/unload registration.
