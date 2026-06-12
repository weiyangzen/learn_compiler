# Research: sources/linux/net/ethtool/module_fw.h

## Purpose
`module_fw.h` defines shared structures and prototypes for module firmware flashing. It connects netlink orchestration in `module.c` with the CMIS firmware update implementation and notification callbacks.

## Important APIs/Data Structures
- `struct ethnl_module_fw_flash_ntf_params` records sender port ID, sequence number, and whether the sender socket closed.
- `struct ethtool_module_fw_flash_params` stores an optional big-endian module password and validity bit.
- `struct ethtool_cmis_fw_update_params` packages the target netdevice, flash parameters, notification parameters, and firmware pointer.
- `struct ethtool_module_fw_flash` is the scheduled work container, with list linkage, netdevice tracker, `work_struct`, and CMIS update parameters.
- Prototypes include socket destroy cleanup, notification helpers for error/start/complete/progress, and `ethtool_cmis_fw_update()`.

## Control Flow
The header itself has no executable control flow. Its structures are populated by the firmware flash action path before work is scheduled, consumed by the worker and CMIS updater, and used by notification helpers to report progress back to the initiating netlink socket.

## Dependencies
The header includes UAPI ethtool definitions and local `netlink.h`. It references `struct net_device`, `struct firmware`, `work_struct`, `list_head`, and `netdevice_tracker` through included kernel headers from its consumers.

## Integration Points
`module.c` includes this header to allocate flash work, track socket lifecycle, and send notifications. `netlink.c` uses the socket-private destroy hook that eventually calls `ethnl_module_fw_flash_sock_destroy()`. The actual CMIS update implementation is expected to call the notification functions declared here.

## Risks
This header defines lifetime-carrying structures shared across asynchronous work. Field ownership must remain clear: firmware must be released by the worker, the netdevice reference must be dropped by the worker, and notification parameters must tolerate socket closure. The password field is stored as big-endian data and guarded by a validity bit, so consumers must not use it unconditionally.

## Test/Build Signals
Build signals are successful compilation of `module.c` and the CMIS updater against these prototypes. Tests should indirectly verify that all notification helpers link, socket-close cleanup can mark active work, and async worker cleanup handles all members of `struct ethtool_module_fw_flash`.
