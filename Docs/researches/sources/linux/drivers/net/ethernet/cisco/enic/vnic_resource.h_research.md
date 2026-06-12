# Research: sources/linux/drivers/net/ethernet/cisco/enic/vnic_resource.h

## Purpose
This header defines the vNIC BAR resource table ABI used to discover queue, interrupt, command, and admin-channel MMIO regions.

## Important APIs/Data Structures
- Magic/version constants identify standard vNIC and management-vNIC resource headers.
- `enum vnic_res_type` assigns numeric resource IDs for WQ, RQ, CQ, interrupt controls, PBA, devcmd, devcmd2, SR-IOV interrupt, and admin queues.
- `struct vnic_resource_header`, `struct mgmt_barmap_hdr`, and `struct vnic_resource` describe BAR resource table entries.

## Control Flow
No executable code is present. `vnic_dev_discover_res()` walks these structures in BAR memory until `RES_TYPE_EOL` and records base/count data.

## Dependencies
Uses Linux fixed-width types through including files and must match firmware BAR layout.

## Integration Points
Central to ENIC probe: every queue/control object obtains its MMIO pointer via resource type and index from the table described here.

## Risks
Resource IDs are firmware ABI. Changing numeric values or struct layout would make resource discovery point at wrong MMIO regions. Sparse IDs such as `RES_TYPE_SRIOV_INTR = 45` require array bounds awareness.

## Test/Build Signals
Runtime probe logs and successful resource counts validate this header more than unit tests. Compile-time users validate enum names and struct fields.
