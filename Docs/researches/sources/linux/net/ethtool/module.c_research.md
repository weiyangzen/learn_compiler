# Research: sources/linux/net/ethtool/module.c

## Purpose
`module.c` implements ethtool netlink support for module power mode and module firmware flashing. It provides GET/SET of module power policy/mode and an asynchronous firmware-flash action with per-socket notifications.

## Important APIs/Data Structures
- `struct module_reply_data` contains `struct ethtool_module_power_mode_params`.
- `ethnl_module_request_ops` handles MODULE GET/SET through the generic netlink framework.
- `ethnl_module_fw_flash_act_policy` describes firmware flash action attributes: header, firmware file name, and optional password.
- `module_fw_flash_work_list` tracks active flash work by device and sender port ID, guarded by `module_fw_flash_work_list_lock`.
- `struct ethtool_module_fw_flash`, `struct ethtool_cmis_fw_update_params`, and related notification parameter structures are declared in `module_fw.h`.
- Notification helpers emit start, progress, complete, and error status through unicast generic netlink messages.

## Control Flow
MODULE GET begins ethtool ops and calls `get_module_power_mode()` unless firmware flashing is already in progress. SET validates presence of the power mode policy attribute, blocks during flashing, requires get/set power callbacks, compares current policy, and applies a new policy only when changed.

Firmware flashing starts in `ethnl_act_module_fw_flash()`: parse device header, take RTNL and netdev ops lock, begin ethtool ops, validate required EEPROM page callbacks, reset support, down netdevice state, no active flash, and no split devlink port. `module_flash_fw()` extracts the firmware file and optional password. `module_flash_fw_schedule()` allocates work, requests firmware, verifies module physical ID against supported CMIS module types, marks flash in progress, holds the netdevice, records socket private state, adds the work to the active list, and schedules work. The worker calls `ethtool_cmis_fw_update()`, removes list state, clears in-progress, drops references, releases firmware, and frees memory.

Notifications are unicast to the original sender unless `ethnl_module_fw_flash_sock_destroy()` has marked the socket as closed. Each notification includes the common header, flash status, optional error text, and progress counters.

## Dependencies
This file depends on firmware loading, SFP identifiers, devlink port state, netdev lock APIs, ethtool netlink helpers, and CMIS firmware update code exposed through `module_fw.h`. It relies on driver `get_module_power_mode`, `set_module_power_mode`, `get_module_eeprom_by_page`, `set_module_eeprom_by_page`, and `reset` callbacks.

## Integration Points
`netlink.c` registers module GET/SET and module firmware flash action operations, stores per-socket private state, and prevents `NETDEV_PRE_UP` while module flashing is active. `module_fw.h` links this file to CMIS updater internals and to socket destroy cleanup. Legacy ioctl module EEPROM access in `ioctl.c` also checks the same `module_fw_flash_in_progress` flag.

## Risks
Firmware flashing is asynchronous and crosses user socket lifetime, firmware object lifetime, netdevice lifetime, and device administrative state. Error paths must release firmware, work allocation, and netdevice references exactly once. The active-work uniqueness check is per sender port and device, while the device-level in-progress flag prevents concurrent flashes. `module_flash_fw_schedule()` sets `module_fw_flash_in_progress` before later registration steps, so error paths rely on caller validation and worker path to clear only scheduled work; this is a sensitive area for audit.

## Test/Build Signals
Tests should cover MODULE GET/SET no-op and unsupported callbacks, power operations blocked during flashing, flash validation failures for up devices and split ports, unsupported module IDs, firmware request failure, duplicate flash request, socket close before notification, and complete/error/progress notification formatting. Build signals include `module_fw.h` prototypes and `netlink.c` command registration.
