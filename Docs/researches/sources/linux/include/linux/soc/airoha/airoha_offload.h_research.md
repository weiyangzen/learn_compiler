# Research: sources/linux/include/linux/soc/airoha/airoha_offload.h

## Purpose
Defines Airoha PPE and NPU offload interfaces shared by networking, WLAN, and acceleration drivers. It covers handle acquisition, operation callbacks, DMA descriptor layouts, WLAN firmware command IDs, and disabled-build stubs.

## Important APIs/Data Structures
`struct airoha_ppe_dev` exposes TC block setup and SKB check callbacks. Packed `struct airoha_npu_rx_dma_desc` and `struct airoha_npu_tx_dma_desc` define hardware DMA descriptors with masks for done bits, lengths, packet IDs, FOE IDs, radio/VAP IDs, and priorities. WLAN set/get enums enumerate firmware commands. `struct airoha_npu` stores provider state and callbacks for PPE initialization, FOE programming, WLAN messaging, queue address lookup, and IRQ control.

## Control Flow
Consumers acquire a PPE or NPU handle, then inline wrappers dispatch through the provider's `ops` table. If the provider config is absent, getters return `NULL`, mutating calls return `-EOPNOTSUPP`, and read-like helpers return zero.

## Dependencies
Depends on SKB, spinlock, workqueue, DMA, regmap, device, and GFP types. Behavior is gated by `CONFIG_NET_AIROHA` and `CONFIG_NET_AIROHA_NPU`.

## Integration Points
The interface connects Ethernet offload, TC setup, PPE flow checking, NPU SRAM/FOE programming, and WLAN firmware control paths. Descriptor definitions are hardware/firmware ABI.

## Risks
Wrappers call function pointers without null checks, so callers must use only initialized handles. Packed descriptor layout and command IDs must not drift from hardware or firmware expectations.

## Test/Build Signals
Build signals include enabled and disabled config combinations. Runtime signals include successful handle get/put, TC offload setup, SKB flow checks, DMA ring progress, WLAN message round trips, and IRQ status changes.
