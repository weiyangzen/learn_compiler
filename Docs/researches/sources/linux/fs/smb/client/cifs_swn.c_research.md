# Research: sources/linux/fs/smb/client/cifs_swn.c

## Purpose
This file implements Service Witness Protocol notification registration for the CIFS client through generic netlink. It registers shares with a userspace witness daemon, tracks registrations by id, handles resource-change and client-move notifications, and triggers reconnects when clustered SMB resources move or change availability.

## Important APIs/Data Structures
- `struct cifs_swn_reg` stores registration id, kref, network/share names, notification flags, and tcon.
- `cifs_swn_register` and `cifs_swn_unregister` manage registration references and userspace messages.
- `cifs_swn_notify` handles generic-netlink notifications from userspace.
- `cifs_swn_dump` emits registration state to seq_file debug output.
- `cifs_swn_check` resends registrations, used for retry/health paths.
- `cifs_swnreg_idr` and `cifs_swnreg_idr_mutex` own registration lookup and lifetime.

## Control Flow
Registration calls `cifs_get_swn_reg`, which finds an existing registration for the tcon's network/share names or allocates a new idr entry. It extracts host/share names from `tree_name`, enables net/share notifications, enables IP notifications for scale-out shares, and stores the tcon. `cifs_swn_send_register_message` then builds a netlink message with registration id, names, current or SWN override address, notification flags, and authentication information. Kerberos sends a flag; NTLM-style auth includes username, password, and domain when present.

Unregistration finds the matching registration, drops its kref, and the final release sends an unregister message, removes the idr entry, and frees names. Notifications look up the registration id, read notification type, then either signal reconnect on resource state changes or handle client move by storing a new destination address, unregistering/registering around the new address, and waking CIFS reconnect logic.

## Dependencies
The file depends on generic netlink, CIFS netlink family definitions, idr, kref, mutexes, CIFS tcon/session/server state, security selection, hostname/share extraction helpers, reconnect signaling, and seq_file debug output.

## Integration Points
It integrates with `cifs_debug.c` through `cifs_swn_dump`, with CIFS reconnect paths through `cifs_signal_cifsd_for_reconnect`, with server address selection through `use_swn_dstaddr`, and with userspace witness daemons through `CIFS_GENL_CMD_SWN_*` messages.

## Risks
Registration lifetime is shared across tcons matching network/share names and depends on correct kref/idr locking. Netlink multicast failures during register are logged but not fatal because retry is expected. Sending NTLM credentials to userspace witness support is sensitive. Client-move handling must preserve ports and avoid recursive registration inconsistency while holding server locks.

## Test/Build Signals
Build requires `CONFIG_CIFS_SWN_UPCALL`. Runtime signals include registering a witness share, duplicate registration reference counting, unregister final release, resource available/unavailable notifications, client move to IPv4/IPv6 addresses, reconnect triggering, registration retry through `cifs_swn_check`, and DebugData witness dump output.
