# Research: sources/linux/drivers/infiniband/hw/ionic/ionic_lif_cfg.h

## Purpose
`ionic_lif_cfg.h` declares the RDMA driver's cached view of the parent Ionic LIF and its firmware-advertised RDMA capabilities. It also defines version/page-size/expedited-doorbell constants and accessors implemented in `ionic_lif_cfg.c`.

## Important APIs/Data Structures
The main data structure is `struct ionic_lif_cfg`. It stores hardware and LIF pointers, LIF indices, doorbell id/count/page/physical address, interrupt control, RDMA resource capacities, queue base/count/type values, stats type, UDMA layout, RDMA version/opcode counts, maximum WQE stride, and expedited-doorbell support flags.

The public API is `ionic_fill_lif_cfg()`, `ionic_lif_netdev()`, `ionic_lif_fw_version()`, and `ionic_lif_asic_rev()`. Constants include `IONIC_VERSION()`, `IONIC_PAGE_SIZE_SUPPORTED`, and `IONIC_EXPDB_*` WQE-size bits.

## Control Flow
The header defines no runtime control flow. Its fields are populated during RDMA auxiliary probe and then read throughout device registration, admin setup, datapath doorbell ringing, resource allocation, stats setup, and query callbacks.

## Dependencies
The structure references `struct device`, `struct ionic_lif`, `struct ionic_intr`, and `struct net_device` types that are supplied by kernel and Ionic network-driver headers in implementation files. It is included by `ionic_ibdev.h`, which makes it transitively visible to most Ionic RDMA files.

## Integration Points
`ionic_ibdev.c` uses resource count and identity fields for RDMA device limits. `ionic_datapath.c` uses `dbpage` and SQ/RQ/CQ qtypes for doorbells. `ionic_hw_stats.c` checks `stats_type`, `admin_opcodes`, and `hwdev`. Resource allocation uses QP/CQ/MR/AH/dbid counts. Page-table and queue code use `hwdev` for DMA mapping through callers.

## Risks
Because this is a cached capability structure, stale or partially initialized fields can corrupt many subsystems. The qtype and count fields must be coherent with firmware identity. The version macro shifts major/minor fields into a comparable integer; callers must pass raw fields consistently. `dbpage` and `intr_ctrl` are I/O memory pointers and must not be treated as regular memory.

## Test/Build Signals
Compilation should catch missing type declarations through including files. Runtime signals include valid RDMA limits in `query_device`, correct doorbell writes in datapath/admin queues, stats only registering when supported by `stats_type`, and firmware version/ASIC revision accessors returning parent-device values.
