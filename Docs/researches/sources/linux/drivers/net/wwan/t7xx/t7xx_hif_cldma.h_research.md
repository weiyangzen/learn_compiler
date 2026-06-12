# Research: sources/linux/drivers/net/wwan/t7xx/t7xx_hif_cldma.h

## Purpose
Defines the high-level CLDMA host-interface data structures and APIs for T7xx control-plane DMA. It models descriptor rings, queue state, controller state, CLDMA IDs, and configuration modes.

## Important APIs/Data Structures
`enum cldma_id` distinguishes modem and AP CLDMA units. `struct cldma_gpd` is the packed general-purpose descriptor shared with hardware. `struct cldma_request` tracks a GPD, DMA address, SKB, mapped buffer, and ring list node. `struct cldma_ring` stores circular request lists and packet size. `struct cldma_queue` stores queue direction, pointers for done/refill/next TX, budget, locks, wait queue, worker, and receive callback. `struct cldma_ctrl` owns queues, rings, active bitmaps, DMA pool, PM entity, hardware info, and late-init state.

## Control Flow
The header supports lifecycle flow: allocate a CLDMA controller, initialize workqueues/PM, switch queue configuration to allocate descriptor rings, start hardware queues, send SKBs, handle stop/reset, and exit.

## Dependencies
Depends on Linux DMA pool, PCI, SKB, spinlock, wait queue, workqueue, T7xx CLDMA hardware definitions, and T7xx PCI structures.

## Integration Points
Included by `t7xx_hif_cldma.c` and other T7xx control-plane modules that submit SKBs or manage modem control DMA.

## Risks
The descriptor layout and GPD flags are hardware ABI. Queue counts are inherited from `t7xx_cldma.h`; code using arrays must respect different TX/RX counts. `recv_skb` callbacks determine packet ownership, so callback contracts must be explicit.

## Test/Build Signals
Compilation validates the interface across T7xx modules. Runtime validation should assert ring pointer initialization, GPD alignment, budget accounting, and queue state transitions through shared/dedicated configurations.
