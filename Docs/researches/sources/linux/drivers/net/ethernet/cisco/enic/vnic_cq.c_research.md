# Research: sources/linux/drivers/net/ethernet/cisco/enic/vnic_cq.c

## Purpose
This file implements allocation, initialization, cleaning, and freeing of generic vNIC completion queues.

## Important APIs/Data Structures
- `vnic_cq_alloc()` and `vnic_cq_alloc_with_type()` bind a CQ control resource and allocate its DMA descriptor ring.
- `vnic_cq_init()` writes ring base/size, color mode, head/tail, interrupt, and message fields into CQ MMIO controls.
- `vnic_cq_clean()` resets software clean state, hardware head/tail/color, and clears the descriptor ring.

## Control Flow
Allocation hooks the hardware resource through `vnic_dev_get_res()` and then allocates a coherent ring. Initialization writes the DMA base with `VNIC_PADDR_TARGET` and configures interrupt delivery. Cleanup resets software indices and hardware registers for reuse.

## Dependencies
Depends on `vnic_dev` resource/ring helpers, `vnic_cq.h` MMIO control layout, PCI DMA allocation, and ENIC logging helpers.

## Integration Points
Used by ENIC resource allocation for both RX and TX completion queues. Service code in `enic_rq.c` and `enic_wq.c` advances the software clean pointer declared in `vnic_cq.h`.

## Risks
CQ color initialization must match service-loop expectations. Descriptor size must match the completion format chosen by the caller, especially extended receive CQs.

## Test/Build Signals
Build validates control register and ring helper usage. Runtime signals are successful interrupt/completion delivery and clean queue reset during open/close.
