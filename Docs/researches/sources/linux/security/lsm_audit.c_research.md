# Research: sources/linux/security/lsm_audit.c

## Purpose
This file provides common auditing helpers used by multiple LSMs. It converts packet/socket/object metadata into audit records and wraps generic audit emission with optional LSM-specific callbacks.

## Important APIs/Data Structures
- `ipv4_skb_to_auditdata()` and `ipv6_skb_to_auditdata()` populate `common_audit_data` network fields from sk_buffs.
- `audit_log_lsm_data()` formats common audit data types including path, file, inode, task, network, key, kmod, lockdown, anon inode, and netlink message data.
- `common_lsm_audit()` creates an `AUDIT_AVC` record and calls pre/post audit callbacks.

## Control Flow
Packet helpers extract IP addresses, skip non-initial fragments where appropriate, and fill transport ports for TCP, UDP, and SCTP. `audit_log_lsm_data()` switches on `common_audit_data.type` and formats the matching union member. `common_lsm_audit()` starts an audit buffer with atomic allocation flags, emits common data, invokes optional callbacks, and ends the record.

## Dependencies
The file depends on audit infrastructure, networking headers for IPv4/IPv6/TCP/UDP/SCTP/Unix sockets, filesystem path/inode helpers, key support when configured, and lockdown reason strings.

## Integration Points
LSMs call these helpers through common audit APIs to avoid duplicating audit formatting. Landlock task denials, lockdown records, and other modules can feed `common_audit_data` into this path.

## Risks
Audit union size is guarded by `BUILD_BUG_ON`, but adding new audit data can still risk stack growth or missing formatting. Network parsing must avoid unsafe header access, especially with IPv6 extension headers and partial packets.

## Test/Build Signals
Build variants should include IPv6 and keys enabled/disabled. Runtime tests should validate audit output for path, file, task, IPv4, IPv6, Unix socket, lockdown, and kmod data types.
