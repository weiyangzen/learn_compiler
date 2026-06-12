# Research: sources/linux/drivers/infiniband/hw/ionic/ionic_lif_cfg.c

## Purpose
`ionic_lif_cfg.c` adapts the parent Ionic Ethernet LIF state into the compact `struct ionic_lif_cfg` used by the RDMA driver. It copies hardware device references, doorbell resources, firmware capability counts, queue type metadata, RDMA opcode/version fields, stats support, page-size support, and expedited-doorbell capability.

## Important APIs/Data Structures
The exported functions are `ionic_fill_lif_cfg()`, `ionic_lif_netdev()`, `ionic_lif_fw_version()`, and `ionic_lif_asic_rev()`. The local helper `ionic_get_expdb()` builds a mask of supported expedited doorbell WQE sizes. The central data structure is `struct ionic_lif_cfg` from `ionic_lif_cfg.h`, filled from `struct ionic_lif`, `union ionic_lif_identity`, and the parent Ionic device.

## Control Flow
`ionic_fill_lif_cfg()` reads the LIF identity once during RDMA device creation. It stores the LIF pointer, hardware `struct device`, LIF indices, kernel doorbell id/page, interrupt control pointer, and physical doorbell BAR address. It selects page-size capability from the RDMA identity for firmware version 2.1 or newer, otherwise falls back to fixed supported sizes. It then copies RDMA resource counts and queue type identifiers, sets `udma_count` to two, records stride/opcode/version fields, computes expedited doorbell support, and flags SQ/RQ qtypes with expedited doorbell feature bits.

The remaining helpers return a refcounted netdev, copy firmware version text, or return ASIC revision.

## Dependencies
This file depends on net Ionic internal headers `<ionic.h>` and `<ionic_lif.h>`, RDMA-facing `ionic_lif_cfg.h`, and the parent device identity layout. It assumes the parent LIF is alive while the RDMA auxiliary device is probing and operating.

## Integration Points
`ionic_ibdev.c` calls `ionic_fill_lif_cfg()` before initializing resource allocators, admin queues, stats, and RDMA device attributes. Query callbacks use `ionic_lif_netdev()`, `ionic_lif_fw_version()`, and `ionic_lif_asic_rev()`. Datapath and admin code use the copied qtype ids, doorbell page, UDMA layout, and capability counts.

## Risks
Hardcoding `udma_count = 2` makes the rest of the driver assume two UDMA domains. Capability fields are trusted from firmware identity; inconsistent queue counts or qtype features will affect resource ID allocation and doorbell routing. Version gating for `page_size_supported` must match firmware behavior. `ionic_lif_netdev()` increments the netdev refcount, so all callers must `dev_put()`.

## Test/Build Signals
Build signals are successful inclusion of net Ionic headers and namespace availability. Runtime signals include probe logging sane queue counts, RDMA attributes matching firmware identity, correct firmware string/ASIC revision reporting, correct SQ/RQ/CQ doorbell operation, and no netdev refcount leaks across query paths.
