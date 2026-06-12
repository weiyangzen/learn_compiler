# Research: sources/linux/security/selinux/nlmsgtab.c

## Purpose

This file maps user-generated netlink message types to SELinux permissions for supported netlink socket classes. It supports both legacy per-message read/write permissions and the newer `netlink_xperm` policy capability.

## Important APIs/Data Structures

- `struct nlmsg_perm` pairs a netlink message type with a SELinux permission bit.
- Static tables cover route, tcpdiag/sock_diag, XFRM, and audit netlink message families.
- `selinux_nlmsg_lookup()` is the exported lookup API used by netlink socket checks.
- `nlmsg_perm()` performs linear table lookup.

## Control Flow

`selinux_nlmsg_lookup()` switches on the SELinux socket class. If `selinux_policycap_netlink_xperm()` is enabled, it returns the generic `NLMSG` base permission for the class and lets extended permissions distinguish `nlmsg_type`. Otherwise it looks up the concrete message type in the relevant static table. Audit user-message ranges map to relay permission when extended permissions are not enabled. Unknown classes or unsupported message types return errors.

## Dependencies

The file depends on Linux netlink, rtnetlink, inet_diag, xfrm, audit, and sock_diag constants plus generated SELinux class/permission constants from `flask.h` and `av_permissions.h`.

## Integration Points

SELinux netlink socket send paths use `selinux_nlmsg_lookup()` to determine what permission to check before allowing userspace messages. The `netlink_xperm` capability integrates this table with extended permission decisions.

## Risks

The route and XFRM cases use `BUILD_BUG_ON()` to force table updates when upstream message max constants change. Missing table entries cause denials for legacy policies. Generic netlink is intentionally not handled because dynamic message type values do not fit the static extended-permission scheme.

## Test/Build Signals

Build signals include successful `BUILD_BUG_ON()` checks against current kernel headers. Runtime signals include correct permission selection for route/XFRM/audit/tcpdiag messages with and without `POLICYDB_CAP_NETLINK_XPERM`, including audit relay ranges.
