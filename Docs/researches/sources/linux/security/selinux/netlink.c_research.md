# Research: sources/linux/security/selinux/netlink.c

## Purpose

This file implements SELinux netlink notifications to userspace for enforcement-mode changes and policy-load events.

## Important APIs/Data Structures

- Static `selnl` stores the SELinux netlink kernel socket.
- `selnl_notify_setenforce()` broadcasts `SELNL_MSG_SETENFORCE`.
- `selnl_notify_policyload()` broadcasts `SELNL_MSG_POLICYLOAD`.
- `sel_netlink_init()` creates the `NETLINK_SELINUX` socket with `SELNLGRP_MAX` groups and non-root receive enabled.

## Control Flow

Notification wrappers pass data to `selnl_notify()`. It computes message length with `selnl_msglen()`, allocates an skb, creates an nlmsghdr, fills the payload with `selnl_add_payload()`, sets destination group `SELNLGRP_AVC`, and broadcasts with `netlink_broadcast()`. Unsupported message types hit `BUG()`.

## Dependencies

The file depends on `linux/selinux_netlink.h` message definitions, core netlink APIs, `init_net`, and SELinux initcall declarations.

## Integration Points

`selinuxfs.c` calls `selnl_notify_setenforce()` after enforcement changes. Policy commit paths call `selnl_notify_policyload()` so userspace AVCs and policy-aware daemons can invalidate caches or reload policy-derived data.

## Risks

The message switch statements use `BUG()` for unknown message types, so only the two supported message constants should reach this layer. `sel_netlink_init()` panics if the socket cannot be created, making netlink setup a hard boot-time requirement when SELinux init reaches this point.

## Test/Build Signals

Runtime signals include userspace receiving SELinux netlink events after `setenforce` and policy reload, correct payload sizes for both message types, and no OOM path except logged allocation failures during notification.
