# Research: sources/linux/include/uapi/linux/selinux_netlink.h

## Purpose
`selinux_netlink.h` defines SELinux netlink notification message and group constants. It lets userspace subscribe to policy and enforcement changes such as AVC-related notifications.

## Important APIs/Data Structures
The header defines `SELNL_MSG_BASE`, message IDs for setenforce and policyload notifications, legacy group masks such as `SELNL_GRP_AVC`, modern `selinux_nlgroups` values, and max group constants. `struct selnl_msg_setenforce` carries the enforcement value, while `struct selnl_msg_policyload` carries the policy sequence number.

## Control Flow
Userspace opens the SELinux netlink socket and subscribes to the AVC group. The kernel sends notification messages when enforcement mode changes or a new policy is loaded. Consumers update caches or enforcement assumptions based on the payload.

## Dependencies
The header depends on Linux fixed-width types and netlink message conventions.

## Integration Points
Integration points include SELinux userspace libraries, policy daemons, audit/logging tools, AVC cache invalidation, and security management utilities.

## Risks
Consumers must handle missed notifications and sequence changes robustly. Message and group constants are ABI-stable, so changes must be additive. Incorrect policyload handling can leave userspace caches stale after policy replacement.

## Test/Build Signals
Signals include UAPI compilation, subscription tests, setenforce notification delivery, policyload sequence updates, and cache invalidation tests in SELinux userspace.

