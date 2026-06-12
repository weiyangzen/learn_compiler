# Research: sources/linux/drivers/infiniband/hw/mana/counters.c

## Purpose
This file exposes MANA RNIC hardware counters through RDMA core hardware statistics.

## Important APIs/data structures
- `mana_ib_port_stats_desc[]` names VF/port-level requester, responder, congestion, byte, packet, and request counters.
- `mana_ib_device_stats_desc[]` names device-level CNP/ECN and congestion counters.
- `mana_ib_alloc_hw_port_stats()` and `mana_ib_alloc_hw_device_stats()` allocate RDMA stats structures.
- `mana_ib_get_hw_stats()` dispatches to device or port counter queries.

## Control flow
Allocation functions return `rdma_alloc_hw_stats_struct()` over the static descriptor arrays. Device stats build a `MANA_IB_QUERY_DEVICE_COUNTERS` request, fill adapter and device IDs, send it through GDMA, and copy response fields into `stats->value[]`. Port stats similarly send `MANA_IB_QUERY_VF_COUNTERS` with message version V2 and copy all VF counters. `mana_ib_get_hw_stats()` treats `port_num == 0` as device scope and nonzero as port scope.

## Dependencies
The file depends on counter enums from `counters.h`, GDMA request helpers, `mdev_to_gc()`, MANA RNIC command structures from `mana_ib.h`, and RDMA stats descriptors.

## Integration points
`device.c` installs port stats ops for RNIC devices and installs device stats ops only when adapter capability flags include `MANA_IB_FEATURE_DEV_COUNTERS_SUPPORT`.

## Risks
The function ignores the `index` argument and refreshes all stats each call. Descriptor order must remain synchronized with enum order and response field assignment. Device counters are capability-gated in registration, but direct calls still assume a valid RNIC adapter handle.

## Test/build signals
Build confirms descriptor arrays match enum sizes. Runtime signals include `rdma statistic` reads returning the array size and GDMA query failures logging `Failed to query ... counters`.
