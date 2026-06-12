# Research: sources/linux/fs/smb/client/cifs_swn.h

## Purpose
This header declares the CIFS Service Witness Notification API and provides compile-time stubs when witness upcall support is disabled.

## Important APIs/Data Structures
- `cifs_swn_register` and `cifs_swn_unregister` attach or detach a tcon from witness notifications.
- `cifs_swn_notify` handles generic-netlink notification messages.
- `cifs_swn_dump` writes registration state to a `seq_file`.
- `cifs_swn_check` retries or refreshes registrations.
- `cifs_swn_set_server_dstaddr` and `cifs_swn_reset_server_dstaddr` manage the server destination override used after witness-directed moves.

## Control Flow
With `CONFIG_CIFS_SWN_UPCALL`, callers use the implemented functions. The inline destination helper copies `server->swn_dstaddr` into `server->dstaddr` only when `use_swn_dstaddr` is set, returning whether it changed the active destination. Reset clears the override flag. Without the config option, all functions are no-op stubs returning success or false.

## Dependencies
The header includes `cifsglob.h` for `TCP_Server_Info` and uses forward declarations for tcon, sk_buff, and genl_info. The dump API depends on seq_file in including contexts.

## Integration Points
CIFS mount/reconnect code can call registration APIs without feature ifdefs because this header supplies stubs. `cifs_debug.c` can always call `cifs_swn_dump`. Connection setup can apply or clear SWN destination overrides through the inline helpers.

## Risks
No-op stubs mean callers must not assume witness support is active just because registration returns zero. Destination override state must be reset after use to avoid reconnecting to stale witness-provided addresses.

## Test/Build Signals
Build signals include both `CONFIG_CIFS_SWN_UPCALL=y` and disabled builds. Runtime signals include active SWN registration and no-op behavior when the feature is compiled out.
