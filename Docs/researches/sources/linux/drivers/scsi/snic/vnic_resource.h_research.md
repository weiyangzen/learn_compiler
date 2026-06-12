# Research: sources/linux/drivers/scsi/snic/vnic_resource.h

## Purpose
This header defines the vNIC resource-table ABI used by the snic driver to discover device regions in PCI BAR space. It names resource types and describes the compact records that point to work queues, completion queues, interrupt controls, device command regions, and related hardware resources.

## Important APIs/data structures
`enum vnic_res_type` is the central identifier set. It includes `RES_TYPE_WQ`, `RES_TYPE_RQ`, `RES_TYPE_CQ`, `RES_TYPE_NIC_CFG`, interrupt-table/control resources, legacy interrupt status, `RES_TYPE_DEVCMD`, pass-through and subvnic resources, multi-queue variants, and `RES_TYPE_DEVCMD2`.

`struct vnic_resource_header` carries the `VNIC_RES_MAGIC` value and version. `struct vnic_resource` records a resource type, BAR number, BAR offset, and resource count.

## Control flow
There is no executable control flow in this header. The expected use is table parsing: validate the resource header magic/version, iterate `struct vnic_resource` entries until `RES_TYPE_EOL`, and map or index the regions by type. Later queue and interrupt allocators use the resource type plus index to obtain the proper MMIO pointer.

## Dependencies
This header relies on fixed-width kernel integer typedefs being available from including code. It has no direct include dependencies of its own. The resource definitions are consumed by `vnic_dev` code and by queue/interrupt modules that request specific `enum vnic_res_type` values.

## Integration points
`vnic_wq.c` uses `RES_TYPE_WQ` for ordinary work queues and `RES_TYPE_DEVCMD2` for the device-command work queue. Interrupt and completion queue code use the same resource-type namespace to locate their control blocks. The table is also an integration boundary with firmware or device configuration memory that publishes resource counts and offsets.

## Risks
The enum values are an ABI with device firmware; reordering or renumbering breaks resource discovery. The `type` field in `struct vnic_resource` is only `u8`, so resource type values must stay within that range. Bad BAR offsets or counts can cascade into invalid MMIO access unless the parser validates table bounds.

## Test/build signals
Build signals are primarily compile-time consistency with `vnic_dev` and resource users. Runtime validation should show successful resource-table discovery, correct queue and interrupt counts, valid MMIO mappings for `RES_TYPE_WQ`, `RES_TYPE_CQ`, `RES_TYPE_INTR_CTRL`, and `RES_TYPE_DEVCMD2`, and graceful probe failure when magic, version, or required resources are invalid.
