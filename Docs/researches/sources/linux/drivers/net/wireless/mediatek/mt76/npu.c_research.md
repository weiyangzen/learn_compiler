# Research: sources/linux/drivers/net/wireless/mediatek/mt76/npu.c

## Purpose
This file connects mt76 devices to Airoha NPU/PPE offload support. It manages NPU RX/TX queue descriptors, IRQ/NAPI polling, PPE flow-offload hooks, and lifecycle setup for devices that use NPU-backed DMA.

## Important APIs/Data Structures
Important exports include `mt76_npu_init`, `mt76_npu_deinit`, `mt76_npu_rx_queue_init`, `mt76_npu_dma_add_buf`, `mt76_npu_check_ppe`, `mt76_npu_net_setup_tc`, and `mt76_npu_disable_irqs`. It manipulates `struct mt76_queue`, `struct mt76_queue_entry`, Airoha NPU RX/TX DMA descriptors, `dev->mmio.npu`, `dev->mmio.ppe_dev`, and RX token/page-pool buffers.

## Control Flow
Initialization obtains NPU and PPE devices, reserves memory, switches `dev->dma_dev`, configures HWRRO mode and token size, then publishes pointers through RCU. RX queues allocate NPU descriptors, request per-queue IRQs, enable NAPI, and prefill page-pool buffers. IRQs disable NPU queue interrupts and schedule NAPI. The NAPI poll dequeues completed descriptors, builds SKBs including fragments, passes them to `drv->rx_skb`, refills descriptors, and completes polling. TC setup binds clsact ingress blocks to PPE callbacks.

## Dependencies
Dependencies include `mt76.h`, `dma.h`, `mt76_connac.h`, Linux TC flow block APIs, page-pool DMA helpers, NAPI, RCU, and external `airoha-npu`/`airoha-eth` APIs.

## Integration Points
The file integrates with mt76 RX/TX queue operations, hardware RRO, PPE flow offload, mac80211 netdev TC setup, and driver RX callbacks.

## Risks
Descriptor ownership and queue accounting are delicate: missed DONE bits, wrong fragment counts, or cleanup races can leak page-pool buffers or corrupt RX SKBs. RCU-protected NPU/PPE pointers require correct mutex/RCU pairing during init, deinit, IRQ, and TC callbacks. The TX path has an explicit TODO for nonlinear SKBs.

## Test/Build Signals
Build requires Airoha NPU/PPE declarations. Runtime signals include successful module autoload, NPU queue IRQ registration, RX packets via NAPI, PPE flow-offload acceptance, and clean deinit without page leaks.
