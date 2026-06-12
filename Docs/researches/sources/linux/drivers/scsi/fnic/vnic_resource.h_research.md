# Research: sources/linux/drivers/scsi/fnic/vnic_resource.h

## Purpose
This header defines the Cisco vNIC BAR resource table format used to discover hardware queue, interrupt, and device-command regions.

## Important APIs/Data Structures
`VNIC_RES_MAGIC` and `VNIC_RES_VERSION` identify the resource header. `enum vnic_res_type` enumerates resource kinds including WQ, RQ, CQ, interrupt control/table/PBA, DEVCMD, DEVCMD2, and MQ variants. `struct vnic_resource_header` and `struct vnic_resource` describe the BAR-resident table entries.

## Control Flow
`vnic_dev_discover_res()` in `vnic_dev.c` walks this table until `RES_TYPE_EOL`, validates resource bounds, and records MMIO base/count for supported resource types.

## Dependencies
This is a low-level ABI header and depends only on fixed-width kernel integer types being available to includers.

## Integration Points
All vNIC queue and command allocation functions obtain control blocks through resource types defined here.

## Risks
The enum values and table layout are hardware/firmware ABI. Any mismatch with BAR contents prevents resource discovery or maps wrong registers.

## Test/Build Signals
Builds validate enum references. Runtime signals include successful BAR magic/version checks and nonzero counts for WQ/RQ/CQ/interrupt resources.
