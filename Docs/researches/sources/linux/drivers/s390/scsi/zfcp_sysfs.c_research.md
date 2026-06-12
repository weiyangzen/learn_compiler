# Research: sources/linux/drivers/s390/scsi/zfcp_sysfs.c

## Purpose
Defines zfcp-specific sysfs attributes for adapters, ports, configured units, SCSI devices, SCSI hosts, and diagnostics.

## Important APIs/Data Structures
Attribute-generation macros include `ZFCP_DEV_ATTR`, `ZFCP_DEFINE_ATTR`, `ZFCP_DEFINE_ATTR_CONST`, `ZFCP_DEFINE_A_ATTR`, `ZFCP_DEFINE_LATENCY_ATTR`, `ZFCP_DEFINE_SCSI_ATTR`, `ZFCP_SHOST_ATTR`, and `ZFCP_DEFINE_DIAG_SFP_ATTR`. Exported attribute group arrays are `zfcp_sysfs_adapter_attr_groups`, `zfcp_port_attr_groups`, `zfcp_unit_attr_groups`, `zfcp_sysfs_sdev_attr_groups`, and `zfcp_sysfs_shost_attr_groups`. `zfcp_sysfs_port_units_mutex`, `zfcp_sysfs_port_is_removing`, and local removal helpers serialize port/unit topology changes.

## Control Flow
Read attributes format current atomic status, WWPN/WWNN, adapter feature data, latency counters, statistics, queue fullness, or diagnostic buffers. Write attributes accept narrowly defined values: `failed` stores only accept zero and trigger ERP reopen/reset, `port_rescan` synchronously schedules scan work, `port_remove` validates and removes an unused port, and `unit_add`/`unit_remove` call the zfcp unit management functions. Diagnostic attributes refresh cached buffers with rate limiting before reading locked data.

## Dependencies
Depends on zfcp adapter/port/unit/SCSI-device structures, ERP operations, FC security formatting, diagnostic buffer APIs, FSF exchange data helpers, QDIO statistics, sysfs/device attributes, and SCSI host/device conversion helpers.

## Integration Points
Adapter groups attach to the CCW device, port and unit groups attach to zfcp device objects, SCSI-device groups are referenced by the zfcp SCSI host template, and SCSI-host groups expose measurement data through the midlayer. The port removal path coordinates with `zfcp_scsi_sdev_init` and `zfcp_unit_add` through the shared port-units mutex.

## Risks
Port removal must not race live units or SCSI devices; the code marks `port->units` as `-1` only after checking both configured units and alive `scsi_device`s. Most recovery stores accept only `0`, so user tooling must follow the ABI exactly. Diagnostic attributes can return `-ENOLINK` or `-EOPNOTSUPP` depending on status and feature bits. Latency reset writes ignore the input payload and clear counters unconditionally.

## Test/Build Signals
Build signals include no duplicate attribute names and successful linkage of group arrays referenced by zfcp host/device setup. Runtime tests should read all adapter, port, unit, sdev, shost, and diagnostics attributes; exercise failed-reset stores; add/remove units; rescan ports; and verify busy port removal returns `-EBUSY`.
