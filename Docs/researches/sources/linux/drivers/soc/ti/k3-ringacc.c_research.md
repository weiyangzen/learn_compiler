# Research: sources/linux/drivers/soc/ti/k3-ringacc.c

## Purpose
Implements the TI K3 NAVSS Ring Accelerator service used by DMA and packet clients to allocate, configure, reset, push to, pop from, and interrupt-map hardware rings. It supports standalone Ring Accelerator instances and the dual forward/reverse ring layout embedded in K3 DMA controllers.

## Important APIs/Data Structures
Key exported APIs are `k3_ringacc_request_ring`, `k3_ringacc_request_rings_pair`, `k3_ringacc_ring_cfg`, `k3_ringacc_ring_free`, `k3_ringacc_ring_reset`, `k3_ringacc_ring_reset_dma`, `k3_ringacc_ring_push`, `k3_ringacc_ring_push_head`, `k3_ringacc_ring_pop`, `k3_ringacc_ring_pop_tail`, `k3_ringacc_get_ring_id`, `k3_ringacc_get_tisci_dev_id`, `k3_ringacc_get_ring_irq_num`, `of_k3_ringacc_get_by_phandle`, and `k3_ringacc_dmarings_init`. Internal state centers on `struct k3_ringacc`, `struct k3_ring`, `struct k3_ring_state`, `struct k3_ring_ops`, MMIO register layouts, proxy tracking bitmaps, and TI-SCI resource ranges.

## Control Flow
Probe discovers TI-SCI, ring counts, MSI domains, MMIO regions, proxy counts, and general-purpose ring ranges, then publishes the instance on a global list. Clients request rings by explicit ID or from the TI-SCI GP range, optionally with proxy access, configure DMA-coherent ring memory and TI-SCI ring mode, then use operation tables for memory, message, proxy, or DMA-ring access. Push/pop paths maintain cached occupancy/free counters and ring doorbells; DMA rings have special forward/reverse pop behavior and teardown-marker handling. Removal only unregisters the instance from the lookup list.

## Dependencies
Depends on platform resources named `rt`, `fifos`, `proxy_gcfg`, `proxy_target`, or `ringrt`, DMA coherent allocation, TI-SCI ring configuration/resource APIs, TI-SCI INTA MSI domains, OF phandles, irqdomain/MSI helpers, `linux/dma/ti-cppi5.h`, and the public K3 ringacc header.

## Integration Points
K3 UDMA/BCDMA/PKTDMA clients use this file for ring allocation and data movement. Device tree users look up ring accelerators through phandles, and interrupts are exposed through the TI-SCI INTA MSI domain using the ring ID as MSI index. `soc_device_match` enables the AM65X SR1.0 DMA ring reset workaround.

## Risks
Ring ownership and shared-ring reference counts are subtle because module references, bitmaps, proxy IDs, and TI-SCI state must stay balanced. DMA ring reset uses a doorbell wrap workaround with very large counts, so occupancy calculation and mode restore must be correct. Several APIs return unsigned `u32` while encoding `-EINVAL`, and message/proxy pop-tail helpers route through head access, so callers must follow supported modes carefully.

## Test/Build Signals
Build with the K3 SoC ringacc driver, TI-SCI protocol, DMA mapping, and TI-SCI INTA MSI support enabled. Runtime signals include probe messages for ring/proxy counts, successful TI-SCI ring configuration, MSI allocation via `k3_ringacc_get_ring_irq_num`, DMA client traffic through push/pop, teardown marker delivery, and suspend/remove paths that do not leak busy rings.
