# Research: sources/linux/drivers/net/ethernet/amd/pds_core/devlink.c

## Purpose
`devlink.c` provides management integration for `pds_core`. It implements devlink parameter get/set/validate for VNET enablement, firmware flash update dispatch, devlink info reporting, and firmware health reporter diagnosis.

## Important APIs/Data Structures
Public functions are `pdsc_dl_enable_get()`, `pdsc_dl_enable_set()`, `pdsc_dl_enable_validate()`, `pdsc_dl_flash_update()`, `pdsc_dl_info_get()`, and `pdsc_fw_reporter_diagnose()`. The important data structures are `struct devlink`, `struct devlink_param_gset_ctx`, `struct devlink_info_req`, `struct devlink_health_reporter`, `struct pdsc`, `struct pdsc_viftype`, and `struct pds_core_fw_list_info`.

## Control Flow
VIF-type lookup scans `pdsc->viftype_status` for the requested devlink parameter ID. Get returns the stored `enabled` state. Set rejects unsupported entries, updates the enabled state, then iterates known VFs: enabling calls `pdsc_auxbus_dev_add()` for the VIF type, while disabling calls `pdsc_auxbus_dev_del()`. Validate rejects unknown or unsupported VIF types.

Firmware flash update is a thin wrapper that calls `pdsc_firmware_update()` with the devlink-provided firmware blob. Info reporting issues a `PDS_CORE_FW_GET_LIST` device command under `devcmd_lock`, copies firmware slot data from command data registers, reports stored firmware versions under stable slot names, then reports running firmware, ASIC ID, ASIC revision, and serial number. Health diagnosis reports a textual health state plus state bits, firmware generation, and recovery count.

## Dependencies
The file depends on `core.h`, devlink APIs, device-command helpers from `dev.c`, firmware update helper from `fw.c`, auxiliary device creation from `auxbus.c`, and VIF type initialization from `core.c`.

## Integration Points
`main.c` installs `pdsc_dl_info_get()` and `pdsc_dl_flash_update()` in PF devlink ops, registers `pdsc_dl_params`, and creates the firmware health reporter using `pdsc_fw_reporter_diagnose()`. `auxbus.c` and VIF state determine whether devlink enablement creates actual auxiliary devices.

## Risks
The enable setter changes `vt_entry->enabled` before attempting all VF auxiliary-device operations; if one VF add fails, earlier changes are not rolled back. Info reporting depends on firmware command success but still calculates list length from the copied structure; callers should handle returned errors from devlink version puts. Health diagnosis locks `config_lock`, but some reported numeric fields are read after unlocking, so values can be observational rather than transactional.

## Test/Build Signals
Build signals include devlink API compatibility and linked `pdsc_firmware_update()`/auxbus symbols. Runtime signals include `devlink dev info` showing running/stored firmware and serial data, `devlink dev param` get/set behavior for VNET enablement, auxiliary devices appearing/disappearing for VFs, successful `devlink dev flash`, and health reporter diagnosis reflecting firmware recovery state.
