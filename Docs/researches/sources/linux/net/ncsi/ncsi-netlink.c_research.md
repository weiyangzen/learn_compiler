# Research: sources/linux/net/ncsi/ncsi-netlink.c

## Purpose

This file exposes NC-SI management through generic netlink. It allows user space to query package/channel information, set or clear preferred interfaces, send raw NC-SI commands, configure package/channel masks, enable multi-package or multi-channel operation, and receive raw command responses, timeouts, or errors.

## Important APIs and Data Structures

The generic netlink family is `NCSI`. Attribute validation is defined by `ncsi_genl_policy`. Operations are listed in `ncsi_ops[]` for `NCSI_CMD_PKG_INFO`, `NCSI_CMD_SET_INTERFACE`, `NCSI_CMD_CLEAR_INTERFACE`, `NCSI_CMD_SEND_CMD`, `NCSI_CMD_SET_PACKAGE_MASK`, and `NCSI_CMD_SET_CHANNEL_MASK`.

Externally used helpers are `ncsi_send_netlink_rsp()`, `ncsi_send_netlink_timeout()`, and `ncsi_send_netlink_err()`, declared in `ncsi-netlink.h` and called from response/timeout paths. Local helpers serialize package and channel state through nested attributes.

## Control Flow

Most operations first resolve an ifindex to `struct ncsi_dev_priv` with `ndp_from_ifindex()`. Package info commands allocate a reply skb and nest package and channel attributes including link state, active/forced flags, version, firmware string, and VLAN IDs. Dump mode iterates packages through `cb->args[0]`.

Set/clear interface operations update package and channel whitelists, preferred channel state, and multi-mode flags under locks, then trigger `ncsi_reset_dev()` unless a reset is already in progress. Raw command send validates package/channel IDs and data length, extracts the command header, fills `struct ncsi_cmd_arg` as netlink-driven, and calls `ncsi_xmit_cmd()`. Response, timeout, and error helpers build unicast netlink messages back to the original sender.

## Dependencies

The file depends on generic netlink APIs, public UAPI definitions in `uapi/linux/ncsi.h`, private NC-SI topology from `internal.h`, packet layouts from `ncsi-pkt.h`, and command/reset helpers from `ncsi-manage.c` and `ncsi-cmd.c`.

## Integration Points

It integrates user-space policy decisions into the management state machine by changing masks/preferred channels and asking management to reset/reconfigure. It integrates raw command responses with `ncsi-rsp.c`, which calls `ncsi_send_netlink_rsp()` after validating and handling netlink-driven responses, and with request timeout handling in `ncsi-manage.c`.

## Risks

Raw command support exposes caller-provided payloads, so length and ID validation are important. The `NCSI_ATTR_DATA` policy allows up to 2048 bytes but command serialization depends on header payload length. Several `nla_put_*()` calls do not check return values in info serialization and response helpers, so small skb allocation could lose attributes or fail late. `ndp_from_ifindex()` temporarily gets a netdevice and returns private NC-SI state after `dev_put()`, relying on NC-SI device lifetime stability outside that device reference.

## Test and Build Signals

Build signals include generic netlink registration at `subsys_initcall()` and successful compilation with NC-SI UAPI attributes. Runtime tests should exercise package info get/dump, preferred package/channel set and clear, package/channel masks with and without HWA, raw command success, response validation failure, raw command timeout, invalid ifindex, invalid package/channel IDs, and concurrent reset while netlink operations run.
