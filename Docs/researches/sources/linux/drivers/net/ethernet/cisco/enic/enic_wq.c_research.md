# Research: sources/linux/drivers/net/ethernet/cisco/enic/enic_wq.c

## Purpose
This file implements ENIC transmit completion handling. It decodes WQ completion queue entries, unmaps DMA buffers, frees completed SKBs, updates TX completion statistics, and wakes stopped netdev subqueues when descriptors become available.

## Important APIs/Data Structures
- `enic_free_wq_buf()` unmaps SOP buffers with `dma_unmap_single()` and continuation buffers with `dma_unmap_page()`.
- `enic_wq_cq_service()` drains a TX completion queue up to a work budget.
- Internal `enic_wq_cq_desc_dec()` supports normal and extended WQ completion index masks.
- Uses `struct vnic_wq_buf`, `struct cq_desc`, ENIC WQ stats, and Linux netdev TX queues.

## Control Flow
CQ service reads the current descriptor, decodes color/type/q/completed-index with a read barrier after color, and loops until the CQ color indicates no more work. Each completion locks the ENIC WQ, services all buffers through `vnic_wq_service()`, frees DMA/SKB resources, wakes the netdev subqueue if descriptor availability is above the threshold, then advances the CQ clean pointer.

## Dependencies
Depends on `vnic_wq.h` ring service helpers, `vnic_cq.h` CQ traversal, `cq_desc.h` completion layout, ENIC queue state from `enic.h`, and netdev queue helpers from `<net/netdev_queues.h>`.

## Integration Points
Called from the ENIC NAPI/interrupt completion path for TX CQs. It pairs with the transmit descriptor posting logic that stores SKBs and DMA addresses in `struct vnic_wq_buf`.

## Risks
The `ext_wq` decision derives from CQ ring size, so size/config mismatches can decode the wrong completed-index bits. Locking must remain aligned with transmit posting or descriptor availability and queue wakeups can race.

## Test/Build Signals
Build validates CQ and WQ types. Runtime signals are TX completion counters, CQ byte counters, queue wake counters, and absence of DMA unmap warnings or stuck TX queues.
