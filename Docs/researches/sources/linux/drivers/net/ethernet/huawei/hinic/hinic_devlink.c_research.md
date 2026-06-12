# Research: sources/linux/drivers/net/ethernet/huawei/hinic/hinic_devlink.c

## Purpose
`hinic_devlink.c` implements HiNIC devlink support. It handles firmware flash updates through devlink and creates health reporters for hardware fault and firmware watchdog diagnostics.

## Important APIs/data structures
Public functions allocate, free, register, and unregister devlink instances and create/destroy health reporters. Firmware update logic uses `struct fw_image_st`, `struct host_image_st`, and `struct fw_section_info_st` from `hinic_devlink.h`. Health dumping consumes `struct hinic_fault_event` and `struct hinic_mgmt_watchdog_info`. Static `hinic_devlink_ops` installs `.flash_update`.

## Control flow
Firmware flashing validates magic, section count, section lengths, image size, duplicate section types, required cold-update sections, and board type. It then sends each non-boot section to firmware in `MAX_FW_FRAGMENT_LEN` chunks through `HINIC_PORT_CMD_UPDATE_FW`, marking first/last fragment and total length. Devlink flash update calls that firmware update path. Health reporter dump paths format hardware fault or firmware watchdog private context into devlink fmsg key/value and binary fields. Reporter creation registers separate `hw` and `fw` reporters and unwinds if the second creation fails.

## Dependencies
The file depends on Linux devlink, netlink extack, firmware APIs, HiNIC port management commands, board-info query support, and hardware device structures. It also depends on devlink private data conversion through `priv_to_devlink()` and `devlink_priv()`.

## Integration points
Main HiNIC device setup owns devlink allocation/registration and stores the devlink pointer in `struct hinic_dev`. Users trigger firmware updates through devlink flash APIs. Fault and watchdog producers elsewhere in the driver can report through the created health reporters with private context dumped by these callbacks.

## Risks
Firmware image parsing trusts fixed header sizes and section metadata after validation; any mismatch can reject valid images or pass malformed ones. Firmware update is destructive and depends on strict chunk sequencing, section type remapping, and board-type matching. Health reporter dumps assume private context points to the expected event structure.

## Test/build signals
Build signals include `NET_DEVLINK` availability selected by Kconfig. Runtime signals include devlink device registration, flash update rejecting malformed images with extack messages, successful fragment transfer logs, and readable `hw` and `fw` health reporter dumps when events are reported.
