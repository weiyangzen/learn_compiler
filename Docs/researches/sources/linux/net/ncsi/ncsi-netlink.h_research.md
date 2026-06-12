# Research: sources/linux/net/ncsi/ncsi-netlink.h

## Purpose

This header declares the NC-SI generic netlink response helpers used outside `ncsi-netlink.c`. It is the small private bridge that lets response and timeout paths report raw netlink command results back to user space.

## Important APIs and Data Structures

The declared APIs are `ncsi_send_netlink_rsp()`, `ncsi_send_netlink_timeout()`, and `ncsi_send_netlink_err()`. They operate on `struct ncsi_request`, optional `struct ncsi_package` and `struct ncsi_channel`, `struct net_device`, and original netlink sequence/port/header data.

The header includes `internal.h`, so it shares the private NC-SI request/package/channel definitions with callers.

## Control Flow

`ncsi-rsp.c` calls `ncsi_send_netlink_rsp()` for successful netlink-driven command responses after response validation and handler dispatch. `ncsi-manage.c` request timeout handling calls `ncsi_send_netlink_timeout()` when a netlink-driven command times out. Error paths in `ncsi-rsp.c` and `ncsi-netlink.c` call `ncsi_send_netlink_err()` to return an `NLMSG_ERROR` message to the initiating port.

## Dependencies

The header depends on Linux netdevice declarations and the NC-SI private header. It intentionally avoids exposing generic netlink family internals; callers only need the helper prototypes.

## Integration Points

It is included by `ncsi-rsp.c`, `ncsi-manage.c`, and `ncsi-netlink.c`. This isolates raw command reply mechanics from the response parser and request timeout code while still giving those paths direct error/timeout reporting capability.

## Risks

Because the header includes `internal.h`, changes to private NC-SI structures can affect all netlink-helper users. The functions assume that `struct ncsi_request` still owns the relevant `cmd` or `rsp` skb when called; calling after `ncsi_free_request()` would be invalid. Timeout and response helpers depend on stored sender sequence and port ID populated by `ncsi_xmit_cmd()` for netlink-driven requests.

## Test and Build Signals

Build signals are successful cross-object references among `ncsi-rsp.o`, `ncsi-manage.o`, and `ncsi-netlink.o`. Runtime signals include raw netlink command responses carrying package/channel IDs and data, timeout notifications for dropped responses, and `NLMSG_ERROR` replies preserving the original netlink header metadata.
