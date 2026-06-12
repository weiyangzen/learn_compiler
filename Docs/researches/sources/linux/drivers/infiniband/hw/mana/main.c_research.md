# Research: sources/linux/drivers/infiniband/hw/mana/main.c

## Purpose
This file provides common MANA RDMA resource management: vPort configuration, PD/ucontext allocation, queue and DMA-region setup, doorbell mmap, port/device queries, adapter capability discovery, EQ creation, RNIC adapter commands, GID/MAC configuration, and RNIC CQ/QP firmware commands.

## Important APIs/data structures
- `mana_ib_cfg_vport()` and `mana_ib_uncfg_vport()` reference-count vPort configuration per PD.
- `mana_ib_alloc_pd()`, `mana_ib_dealloc_pd()`, `mana_ib_alloc_ucontext()`, and `mana_ib_dealloc_ucontext()` manage PD handles and doorbell pages.
- `mana_ib_create_queue()`, `mana_ib_create_kernel_queue()`, and `mana_ib_destroy_queue()` manage userspace and kernel queue backing.
- `mana_ib_create_dma_region()` and `mana_ib_create_zero_offset_dma_region()` create GDMA DMA regions from umems.
- Query and setup APIs include `mana_ib_query_device()`, `mana_ib_query_port()`, `mana_ib_gd_query_adapter_caps()`, `mana_eth_query_adapter_caps()`, `mana_ib_create_eqs()`, and RNIC create/destroy helpers.

## Control flow
Userspace queues pin umem, create a zero-offset DMA region, and store the region handle. Kernel queues allocate GDMA queues and take ownership of their DMA regions. DMA-region creation chooses the best supported page size, sends an initial create request with as many pages as fit, then sends add-pages requests until all blocks are registered. Ucontexts allocate a doorbell page and `mmap` maps the selected physical doorbell page write-combined. RNIC setup creates EQs, an adapter, configures GIDs/MACs, and creates firmware CQs/QPs by transferring DMA-region ownership to firmware handles.

## Dependencies
The file depends on RDMA umem iterators, GDMA command and queue helpers, MANA Ethernet vPort APIs, PCI identity, netdevice state, RDMA port/device attribute structures, and MANA command structures from `mana_ib.h`.

## Integration points
Most other MANA files call into this file for queue memory and firmware resources. `device.c` uses the capability, EQ, RNIC adapter, and GID/MAC APIs during probe. `cq.c` and `qp.c` use create/destroy CQ/QP firmware commands.

## Risks
DMA-region requests are bounded by hardware channel message size, so page-list chunking must be exact. Queue destroy ignores DMA-region destroy failures because recovery is limited. vPort reference counting is per PD and protected by `vport_mutex`; mismatched cfg/uncfg calls can underflow. `mana_ib_query_gid()` intentionally does not populate GID properties.

## Test/build signals
Build coverage needs GDMA command structures and RDMA umem helpers. Runtime signals include successful PD/doorbell allocation, correct userspace mmap of doorbells, adapter caps populated, page-size selection not failing, and RNIC CQ/QP creation returning queue IDs and handles.
