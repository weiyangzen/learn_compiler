# Research: sources/linux/drivers/accel/habanalabs/include/goya/asic_reg/dma_qm_4_regs.h

## Purpose
This file defines the register offsets for DMA queue-manager instance 4, the fifth DMA QMAN block in the Goya register space.

## Important APIs/data structures
The exported interface is the `mmDMA_QM_4_*` constant set. It includes global config/protection/error/status registers, producer queue setup and push registers, completion queue setup and status registers, command-processor message-base registers, LDMA offset registers, fence registers, CP state/debug registers, and PQ/CQ buffer inspection windows.

## Control flow
Software uses this block by enabling the global sub-functions, programming PQ and CQ rings, issuing descriptors, and optionally relying on the command processor to emit DMA register writes based on the configured LDMA offsets. Stopping or draining the engine relies on the same status/fence observation pattern used by the other QMAN instances.

## Dependencies
As with instances 1 through 3, layout semantics are borrowed from `dma_qm_0_masks.h` and the aggregate helpers in `goya_masks.h`. `goya_blocks.h` contributes the base/section metadata and shows this block directly precedes DMA channel 4 in the physical address map.

## Integration points
This instance’s clearest pairing is with `dma_ch_4_regs.h`, because the register map places the QMAN block immediately before that channel block. The file is also part of the whole-device namespace assembled by `goya_regs.h`.

## Risks
The risk profile matches the other replicated QMAN headers: confusing identical layouts across instances, misusing base-address arithmetic, or programming CP LDMA offsets inconsistently with the channel instance that software intends to target. The lack of an instance-specific mask header also means consumers rely on structural sameness as an assumption.

## Test/build signals
Build signals are limited to clean inclusion and symbol references. Runtime signals are exposed through `GLBL_STS0/1`, PQ/CQ status registers, `CQ_IFIFO_CNT`, CP fence state, and `CP_CURRENT_INST_*`, which together show queue advancement, blockage, and command-processor execution progress.
