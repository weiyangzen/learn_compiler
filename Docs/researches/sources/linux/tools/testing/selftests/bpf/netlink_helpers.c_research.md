# Research: sources/linux/tools/testing/selftests/bpf/netlink_helpers.c

## Purpose

`netlink_helpers.c` provides a small rtnetlink helper library for BPF selftests. It opens netlink sockets, sends request messages, receives and filters replies, reports netlink errors, and appends attributes to netlink messages.

## Important APIs and Data Structures

Public functions include `rtnl_open_byproto()`, `rtnl_open()`, `rtnl_close()`, `rtnl_talk()`, `addattr*()`, `addattr_l()`, `addraw_l()`, `addattr_nest()`, and `addattr_nest_end()`. Internal receive helpers `__rtnl_recvmsg()` and `rtnl_recvmsg()` allocate a large enough reply buffer using `MSG_PEEK | MSG_TRUNC`. `struct rtnl_handle` comes from the header and tracks fd, local/peer addresses, sequence number, protocol, and flags.

## Control Flow

Opening initializes the handle, creates a cloexec netlink socket, configures send/receive buffers and optional extended ACKs, binds to requested groups, validates the bound address, and seeds the sequence number. `rtnl_talk()` wraps the request in an iovec, assigns sequence numbers, sends the message, and loops over received buffers until it finds matching ACK/error/data replies. Attribute helpers append aligned rtattrs or raw data to an existing netlink message and update `nlmsg_len`.

## Dependencies

The file depends on Linux netlink/rtnetlink headers via `netlink_helpers.h`, POSIX sockets, time, allocation, and errno APIs. It is derived from iproute2-style libnetlink behavior.

## Integration Points

BPF networking selftests use this helper when they need to configure or query kernel networking state through rtnetlink without pulling in the full iproute2 library. The helpers form a low-level building block for constructing route, link, qdisc, and related netlink messages.

## Risks

The receive loop exits on malformed messages with `exit(1)` in some cases, which is appropriate for tests but abrupt for reusable library use. Extended ACK callback plumbing is present in the internal signature but not used by the public `rtnl_talk()` wrapper. Correct sequence filtering is critical because unrelated multicast messages can share the socket.

## Test and Build Signals

Build success requires Linux netlink headers and selftest include paths. Runtime signals are successful rtnetlink request/ACK exchange, correctly sized reply buffers, no attribute bound overflows, and useful diagnostics for `NLMSG_ERROR` replies.
