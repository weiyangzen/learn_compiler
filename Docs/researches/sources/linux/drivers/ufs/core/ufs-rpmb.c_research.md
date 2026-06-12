# Research: sources/linux/drivers/ufs/core/ufs-rpmb.c

## Purpose
`ufs-rpmb.c` registers UFS RPMB regions as RPMB framework devices and routes RPMB frames through UFS security protocol SCSI commands for OP-TEE style RPMB access.

## Important APIs/Data Structures
- Public APIs: `ufs_rpmb_probe()` and `ufs_rpmb_remove()`.
- `struct ufs_rpmb_dev` stores region id, child `struct device`, registered `struct rpmb_dev`, parent `struct ufs_hba`, and list linkage.
- Static bus type `ufs_rpmb_bus_type` names devices on the `ufs_rpmb` bus.
- `ufs_sec_submit()` sends `SECURITY_PROTOCOL_IN` or `SECURITY_PROTOCOL_OUT` CDBs to `hba->ufs_rpmb_wlun`.

## Control Flow
- Probe skips registration when the RPMB WLUN is absent or advanced RPMB is enabled, validates device ID, initializes `hba->rpmbs`, and registers one child RPMB device per nonzero RPMB region capacity.
- `ufs_rpmb_route_frames()` validates RPMB request/response frame lengths by request type, sends the request, optionally sends a result-read request, then reads the response.
- On registration failure, probe unregisters any regions already added. Remove walks the list, deletes entries, and unregisters devices.

## Dependencies
Depends on the Linux RPMB framework, SCSI command execution, UFS HBA WLUN and device-info fields, big-endian RPMB frame formats, and UFS security protocol constants.

## Integration Points
This file is included when `CONFIG_RPMB` is enabled and is exposed through `ufshcd-priv.h`. It connects UFS devices to the generic RPMB framework used by trusted execution environments and other RPMB consumers.

## Risks
Frame length validation is security-sensitive because malformed RPMB requests cross into secure storage semantics. Device lifetime relies on `device_register()`/`device_unregister()` and `rpmb_dev_unregister()` in release. Advanced RPMB and legacy OP-TEE RPMB paths must remain mutually exclusive.

## Test/Build Signals
Build with `CONFIG_RPMB=y` and verify RPMB region registration logs. Runtime tests should cover key programming, write-counter reads, data writes, data reads, error cleanup on partial registration failure, and removal cleanup.
