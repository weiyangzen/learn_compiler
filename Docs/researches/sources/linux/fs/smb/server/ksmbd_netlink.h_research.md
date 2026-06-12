# Research: sources/linux/fs/smb/server/ksmbd_netlink.h

## Purpose
This header defines the generic-netlink ABI between the ksmbd kernel server and the userspace IPC daemon. It carries startup/shutdown, heartbeat, login, share, tree-connect, RPC, and SPNEGO/Kerberos messages.

## Important APIs/Data Structures
Important ABI structures include `ksmbd_startup_request`, `ksmbd_login_request/response`, `ksmbd_login_response_ext`, `ksmbd_share_config_request/response`, `ksmbd_tree_connect_request/response`, `ksmbd_tree_disconnect_request`, `ksmbd_logout_request`, `ksmbd_rpc_command`, and `ksmbd_spnego_authen_request/response`. The `ksmbd_event` enum defines request/response event IDs and notes that response IDs must equal request IDs plus one. Flag groups define global config, user status, share config, tree request/connection state, RPC methods/status, and config options.

## Control Flow
There is no executable flow. Runtime IPC code serializes these packed or fixed-layout structures into netlink attributes. Variable payloads follow flexible arrays, with helpers such as `KSMBD_STARTUP_CONFIG_INTERFACES()`, `KSMBD_SHARE_CONFIG_VETO_LIST()`, and `ksmbd_share_config_path()` locating embedded data.

## Dependencies
The header depends on Linux integer types and `BIT()`. Because it is an ABI, structure size, field order, and reserved padding are dependencies shared with ksmbd-tools userspace.

## Integration Points
`user_config.c`, `share_config.c`, `tree_connect.c`, `user_session.c`, and `auth.c` consume these structures through IPC helper functions. Startup configuration feeds server globals and transport listening; login/share/tree/RPC events delegate policy to userspace.

## Risks
ABI drift is the main risk. Changing structure layout, enum values, or request/response pairing breaks userspace compatibility. Payload size fields such as `payload_sz`, `veto_list_sz`, and SPNEGO blob lengths must be validated by IPC consumers.

## Test/Build Signals
Build signals are agreement between kernel and userspace headers. Runtime signals include successful daemon heartbeat, startup config import, login/share/tree queries, RPC over IPC, and Kerberos SPNEGO authentication.
