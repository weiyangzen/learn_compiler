# Research: sources/linux/drivers/s390/scsi/zfcp_unit.c

## Purpose
Tracks manually configured zfcp LUNs under a port and provides helpers to register or remove the corresponding SCSI devices.

## Important APIs/Data Structures
Public functions are `zfcp_unit_scsi_scan`, `zfcp_unit_queue_scsi_scan`, `zfcp_unit_find`, `zfcp_unit_add`, `zfcp_unit_sdev`, `zfcp_unit_sdev_status`, and `zfcp_unit_remove`. Internal helpers include `_zfcp_unit_find`, `zfcp_unit_scsi_scan_work`, and `zfcp_unit_release`. The managed object is `struct zfcp_unit`, linked on `port->unit_list` and represented as a `struct device` with `zfcp_unit_attr_groups`.

## Control Flow
Adding a unit takes `zfcp_sysfs_port_units_mutex`, rejects ports marked removing, rejects duplicates, allocates and registers a device, increments the port unit count, links the unit under `unit_list_lock`, unlocks, and starts a manual scan. Queueing scans gets references for each configured unit and schedules `scsi_work` on the SCSI host workqueue. Removing unlinks the unit, removes any present SCSI device, unregisters the zfcp unit device, and drops the lookup reference.

## Dependencies
Depends on zfcp port and adapter structures, SCSI FC rports, SCSI scan/remove APIs, device-model registration, list locks, workqueues, and sysfs coordination helpers from `zfcp_sysfs.c`.

## Integration Points
`zfcp_scsi_rport_register` calls `zfcp_unit_queue_scsi_scan` after FC remote-port creation. `zfcp_scsi_sdev_init` uses `zfcp_unit_find` to validate manually configured LUNs. Sysfs `unit_add` and `unit_remove` stores invoke `zfcp_unit_add` and `zfcp_unit_remove`.

## Risks
Lock ordering is explicit: SCSI host scan mutex can be acquired through scan paths, so `zfcp_unit_add` drops `zfcp_sysfs_port_units_mutex` before directly scanning. Device references from `_zfcp_unit_find` and scheduled work must be balanced. Removal must handle absent SCSI devices and concurrent port removal correctly.

## Test/Build Signals
Build with zfcp sysfs and SCSI support. Runtime signals include successful sysfs unit add/remove, duplicate add returning `-EEXIST`, missing remove returning `-EINVAL`, scans occurring only for online rports, and no leaked device references during repeated add/remove cycles.
