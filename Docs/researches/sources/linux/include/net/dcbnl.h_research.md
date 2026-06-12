# Research: sources/linux/include/net/dcbnl.h

## Purpose
`dcbnl.h` defines kernel interfaces for Data Center Bridging netlink support, including application priority mappings and driver callback operations.

## Important APIs/data structures
Important structures include `struct dcb_app_type`, rewrite and app priority maps, and `struct dcbnl_rtnl_ops`. APIs include DCB app/rewrite set/get/delete helpers and IEEE/CEE notification helpers.

## Control flow
DCB netlink code calls helpers to maintain app mappings and invokes driver-provided `dcbnl_rtnl_ops` callbacks for IEEE 802.1Qaz, CEE, DCBX, buffer, apptrust, peer, and rewrite operations. Drivers attach these ops through the netdevice DCB interface.

## Dependencies
It depends on UAPI DCB netlink definitions from `linux/dcbnl.h`, net devices, list state, and IEEE 802.1Qaz constants.

## Integration points
The header integrates rtnetlink DCB commands with NIC driver hardware capabilities, priority mappings, DSCP/PCP rewrite, peer state reporting, and DCB notifications.

## Risks
The callback table is large and partially optional; unsupported operations must be handled predictably by callers. Mapping helpers must preserve selector/protocol semantics and avoid stale app entries.

## Test/build signals
Build coverage appears when DCB-enabled drivers include the header. Runtime tests should cover `dcbtool`/netlink DCB commands, app priority add/delete/get, notifications, and driver ops returning unsupported paths.
