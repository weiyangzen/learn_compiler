# Research: sources/linux/drivers/nvme/host/zns.c

## Purpose
This file implements NVMe Zoned Namespace support glue for the host driver. It queries ZNS identify data, configures block queue zoned limits, reports zones to the block layer, and prepares zone management send commands.

## Important APIs/data structures
The public functions are `nvme_query_zone_info()`, `nvme_update_zone_info()`, `nvme_ns_report_zones()`, and `nvme_setup_zone_mgmt_send()`. Important NVMe/ZNS data structures include `struct nvme_id_ctrl_zns`, `struct nvme_id_ns_zns`, `struct nvme_zone_info`, `struct nvme_zone_report`, and `struct nvme_zone_descriptor`. The block-layer bridge uses `struct queue_limits`, `struct blk_zone`, and `struct blk_report_zones_args`.

## Control flow
`nvme_query_zone_info()` verifies Zone Append command support using command effects, lazily queries controller append limits, reads namespace ZNS identify data, rejects unsupported zone operation characteristics, validates power-of-two zone size, and returns open/active zone limits. `nvme_update_zone_info()` marks the queue zoned and sets block limits.

`nvme_ns_report_zones()` allocates a bounded vmalloc report buffer, submits Zone Management Receive commands in a loop from a zone-aligned sector, parses descriptors into `blk_zone` records, and advances by the number of zones reported. `nvme_setup_zone_mgmt_send()` translates block zone reset/management requests into NVMe Zone Management Send commands and handles reset-all selection.

## Dependencies
The file depends on NVMe admin and I/O sync command submission, ZNS constants, namespace geometry helpers, block zoned APIs, queue limits, disk capacity, and vmalloc allocation.

## Integration points
Namespace scanning calls the query/update functions when CSI indicates ZNS. The block layer calls report-zones and zone-management setup through NVMe namespace operations. Trace decoding in `trace.c` separately understands the zone management opcodes prepared here.

## Risks
The driver requires Zone Append support; namespaces without it are forced read-only. Non-power-of-two zone sizes and unsupported ZOC features are rejected. Report buffer sizing must respect queue hardware sectors and segment limits to avoid oversized sync commands. Zone descriptor validation rejects unexpected zone types; malformed reports can fail zone reporting.

## Test/build signals
Build signals require block zoned support and NVMe ZNS constants. Runtime signals include identify success, queue limits showing `BLK_FEAT_ZONED`, successful `report_zones`, correct reset-all command formation, warnings for missing Zone Append, and errors for invalid zone sizes or descriptor types.
