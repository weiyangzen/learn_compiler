# Research: sources/linux/tools/testing/selftests/bpf/netlink_helpers.h

## Purpose

`netlink_helpers.h` declares rtnetlink helper types and message-building functions used by BPF selftests. It is the public contract for the companion `netlink_helpers.c` implementation.

## Important APIs and Data Structures

`struct rtnl_handle` stores the netlink fd, local and peer `sockaddr_nl`, sequence number, dump state, protocol, optional dump file, and flags such as `RTNL_HANDLE_F_LISTEN_ALL_NSID`, `RTNL_HANDLE_F_SUPPRESS_NLERR`, and `RTNL_HANDLE_F_STRICT_CHK`. `NLMSG_TAIL()` computes the append position for attributes. The header declares open/close/talk functions and attribute helpers for empty, 8/16/32/64-bit, string, raw, and nested attributes.

## Control Flow

The header has no executable control flow beyond macro expansion. Consumers allocate a `struct rtnl_handle`, open it with `rtnl_open()`, build a `struct nlmsghdr` using `addattr*()` helpers, call `rtnl_talk()`, and close the handle with `rtnl_close()`.

## Dependencies

It includes `<linux/netlink.h>`, `<linux/rtnetlink.h>`, and `<string.h>`. It uses kernel integer typedefs and C stdio's `FILE` through the structure definition.

## Integration Points

The declarations integrate selftest code with the local netlink helper implementation. The `warn_unused_result` attributes on open/talk encourage callers to check netlink setup and request failures.

## Risks

`NLMSG_TAIL()` relies on callers maintaining a valid aligned `nlmsg_len`. The struct exposes fields directly, so tests can mutate protocol or flags in ways the implementation may not fully honor. Missing prototypes for protocol-specific open variants keep most consumers on default rtnetlink unless they include implementation-specific knowledge.

## Test and Build Signals

Build signals are clean compilation of users that include this header and link against `netlink_helpers.c`. Runtime signals come from consumers successfully creating aligned netlink messages and receiving expected kernel replies.
