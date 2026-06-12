# Research: sources/linux/drivers/infiniband/hw/ionic/ionic_hw_stats.c

## Purpose
`ionic_hw_stats.c` exposes Ionic firmware statistics through RDMA core hardware stats and RDMA counter APIs. It initializes global port/device stat descriptors, fetches current values via admin commands, and optionally supports per-counter QP stat aggregation.

## Important APIs/Data Structures
Public functions are `ionic_stats_init()` and `ionic_stats_cleanup()`. The file registers two `ib_device_ops` fragments: `ionic_hw_stats_ops` for `alloc_hw_port_stats` and `get_hw_stats`, and `ionic_counter_stats_ops` for counter allocation, deallocation, QP bind/unbind, and stat update.

Important data structures are `struct ionic_v1_stat`, `struct rdma_stat_desc`, `struct rdma_hw_stats`, `struct ionic_counter_stats`, and `struct ionic_counter`. Firmware interaction goes through `ionic_hw_stats_cmd()`, which posts `IONIC_V1_ADMIN_STATS_HDRS`, `IONIC_V1_ADMIN_STATS_VALS`, `IONIC_V1_ADMIN_QP_STATS_HDRS`, or `IONIC_V1_ADMIN_QP_STATS_VALS`.

## Control Flow
Initialization checks `lif_cfg.stats_type`. Global stats allocate a PAGE_SIZE value buffer and a PAGE_SIZE descriptor buffer, DMA-map the descriptor buffer, issue the stats-header admin command, normalize endian/type fields, allocate RDMA stat descriptors, and attach ops to the IB device. QP stats allocate a `struct ionic_counter_stats`, request QP stat descriptors, initialize an xarray for live counters, and attach counter ops.

Global reads DMA-map `dev->hw_stats_buf`, request current values, unmap, then convert each value according to descriptor type and offset. Counter reads locate the `ionic_counter` by counter id, map its value buffer, zero RDMA totals, iterate bound QPs, request per-QP values by QPID, and accumulate each stat into the RDMA counter array.

## Dependencies
This file depends on DMA mapping APIs, the admin queue functions declared in `ionic_ibdev.h`, firmware stats formats from `ionic_fw.h`, RDMA core stat/counter APIs, xarrays, and list management. It uses `lif_cfg.hwdev` as the DMA device and `lif_cfg.admin_opcodes` to reject unsupported admin commands.

## Integration Points
`ionic_ibdev.c` calls `ionic_stats_init()` before registering the IB device and calls `ionic_stats_cleanup()` during teardown. QP counter binding links `struct ionic_qp::qp_list_counter` into an `ionic_counter`, and QP stat aggregation depends on `qp->qpid`. Firmware stats command availability comes from `ionic_lif_cfg.c`.

## Risks
Descriptor offsets and types are firmware-provided, so `ionic_v1_stat_val()` validates alignment and bounds and returns all ones for invalid descriptors. Counter binding modifies lists without an explicit local lock in this file, so it depends on RDMA counter serialization and QP lifecycle rules. There is a visible duplicate local declaration `int err; int err;` in `ionic_counter_alloc_stats()`, which is a compile-time build risk in this snapshot. Partial initialization failures must free DMA buffers and descriptors correctly.

## Test/Build Signals
The strongest build signal is successful compilation of the counter allocation function and all registered ops. Runtime signals include `rdma_hw_stats` allocation returning the descriptor count, global stat reads returning nonnegative counts for port 1 and `-EINVAL` for other ports, per-QP counters aggregating across multiple bound QPs, and cleanup leaving no xarray entries or leaked PAGE_SIZE buffers.
