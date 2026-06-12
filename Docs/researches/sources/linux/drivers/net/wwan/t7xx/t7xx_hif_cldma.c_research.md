# Research: sources/linux/drivers/net/wwan/t7xx/t7xx_hif_cldma.c

## Purpose
Implements the high-level CLDMA host interface for T7xx modem control traffic. It allocates GPD descriptor rings, maps SKBs for DMA, runs TX/RX ordered workqueues, handles CLDMA interrupts, integrates with PCIe PM, and hands received control packets to the port proxy.

## Important APIs/Data Structures
Public APIs include `t7xx_cldma_alloc`, `t7xx_cldma_init`, `t7xx_cldma_exit`, `t7xx_cldma_hif_hw_init`, `t7xx_cldma_start`, `t7xx_cldma_stop`, `t7xx_cldma_reset`, `t7xx_cldma_switch_cfg`, `t7xx_cldma_send_skb`, `t7xx_cldma_stop_all_qs`, and `t7xx_cldma_clear_all_qs`. Core structures are `struct cldma_ctrl`, `struct cldma_queue`, `struct cldma_ring`, `struct cldma_request`, and `struct cldma_gpd`.

## Control Flow
Allocation maps CLDMA AO/PDN register bases according to CLDMA ID. Init registers PM callbacks, initializes queues, allocates ordered workqueues, and registers PCIe interrupt callbacks. `t7xx_cldma_switch_cfg` performs late allocation of circular TX/RX GPD rings. Start programs hardware start addresses and enables RX queues/interrupts. The ISR masks queue interrupts and queues TX/RX workers. RX workers harvest completed GPDs, unmap buffers, deliver SKBs to port proxy callbacks, allocate replacement buffers, resume queues, and re-enable interrupts. TX sends map SKBs into free GPDs, marks HWO, waits for budget if needed, disables PCI sleep, starts or resumes hardware, and later TX workers unmap/free completed SKBs and wake blocked senders.

## Dependencies
Depends on low-level CLDMA register helpers, T7xx PCI/PCIe MAC interrupt APIs, PCI runtime PM, MHCCIF masking, port proxy receive callbacks, DMA pools, workqueues, wait queues, and SKB DMA mapping.

## Integration Points
Serves the T7xx control plane used by port proxy/control-message code. PM callbacks coordinate CLDMA with PCI suspend/resume and modem sleep locks.

## Risks
Descriptor ring state is protected by both per-queue `ring_lock` and global `cldma_lock`; lock ordering must remain stable. `t7xx_cldma_resume_early` loops over `CLDMA_TXQ_NUM` while indexing `rxq[qno_t]`, which exceeds `CLDMA_RXQ_NUM` and is a notable out-of-bounds risk in the current source. TX mapping errors inside `t7xx_cldma_send_skb` are not checked after `t7xx_cldma_gpd_handle_tx_request`, risking use of a failed descriptor. PM sleep-disable timeouts can leave SKBs queued but not sent.

## Test/Build Signals
Builds in `mtk_t7xx`. Tests should cover shared and dedicated queue configs, control TX under full rings, RX refill failure, interrupt masking/re-enable, stop/reset with active work, suspend/resume, PCIe link absence, and the out-of-bounds resume path under instrumentation.
