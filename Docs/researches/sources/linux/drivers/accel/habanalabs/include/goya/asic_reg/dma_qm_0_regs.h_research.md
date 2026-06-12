# Research: sources/linux/drivers/accel/habanalabs/include/goya/asic_reg/dma_qm_0_regs.h

## Purpose
This header provides the register map for DMA queue-manager instance 0. It is the front-end scheduling and command block for one DMA engine complex, exposing queue rings, completion handling, and a small command processor.

## Important APIs/data structures
The file exports `mmDMA_QM_0_*` offsets. Major groups are global config/protection/error/status registers; producer-queue base, size, PI/CI, push, status, and read throttling; completion-queue control, pointer/status, inflight counts, and read throttling; command-processor message-base registers, LDMA offset registers, fence read/count registers, CP status/current instruction/barrier/debug; plus PQ/CQ buffer debug windows.

## Control flow
The natural control flow is queue-manager oriented. Software enables the block globally, programs PQ and CQ rings, pushes work descriptors, tracks producer/consumer indices and inflight credits, and lets the command processor translate queued commands into lower-level DMA operations using the configured LDMA offsets. Errors and idleness are observed through the global and per-queue status registers.

## Dependencies
Field semantics come from `dma_qm_0_masks.h`. `goya_blocks.h` anchors this block at `mmDMA_QM_0_BASE` with a `0x310` span. `goya_regs.h` includes the header into the aggregate ASIC namespace, and `goya_masks.h` constructs common DMA enable/stop/error helpers from its bitfields.

## Integration points
The obvious downstream integration points are the DMA channel headers, especially when CP-generated LDMA writes target channel registers such as transfer-size, source/destination base, and commit offsets. The queue manager also depends on DMA macro and router policy because queued traffic still traverses those shared blocks.

## Risks
The file defines a raw MMIO ABI with no type safety. PQ and CQ register groups are similar enough to invite ring mixups, and CP offset misconfiguration could redirect command-generated writes into the wrong DMA channel registers. Debug buffer windows at `0x300+` also suggest there are implementation details that should not be touched casually.

## Test/build signals
Build-time signals are correct inclusion and cross-reference from `goya_masks.h`. Runtime signals are extensive: `GLBL_STS0/1`, PQ/CQ status registers, `CQ_IFIFO_CNT`, CP fence counts, and `CP_CURRENT_INST_*` provide strong observability for queue progression and command-processor execution.
