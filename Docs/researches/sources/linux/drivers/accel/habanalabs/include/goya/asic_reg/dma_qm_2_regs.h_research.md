# Research: sources/linux/drivers/accel/habanalabs/include/goya/asic_reg/dma_qm_2_regs.h

## Purpose
This file maps DMA queue-manager instance 2. It is another instantiation of the QMAN register template used to feed DMA execution resources on the Goya device.

## Important APIs/data structures
`mmDMA_QM_2_*` constants cover the same families as the other DMA QMAN headers: global control/protection/error state, producer queue state and push path, completion queue state and throttling, command-processor message bases and LDMA offsets, fence tracking, current instruction readback, and buffer debug accessors.

## Control flow
Software is expected to follow the same queue-programming flow as for instance 0: enable block functions, configure PQ/CQ rings, push or post descriptors, allow the command processor to emit MMIO-style DMA programming writes, and inspect status and fence state to determine drain or failure conditions. The register base for this instance is `0x410000`.

## Dependencies
This header is aggregated by `goya_regs.h` and placed by `goya_blocks.h`, which defines `mmDMA_QM_2_BASE` and a `0x310` maximum offset. Its semantics are inherited from the instance-0 mask file and the aggregate DMA helper macros in `goya_masks.h`.

## Integration points
QMAN instance 2 is part of the DMA scheduling layer. It integrates upward with software queueing logic and downward with DMA channel register programming through the CP LDMA offset model. It also shares global policy context with the DMA macro and router blocks.

## Risks
Because the header is pure address data, the principal risks are incorrect base selection, confusion between PQ and CQ register families, and assuming the command-processor offset registers are self-describing when they are not. Any code generator or table-driven MMIO layer must preserve the exact offsets.

## Test/build signals
Compile-time signals are limited to inclusion and symbol resolution. Runtime observability is good: global status, per-queue counters, `CQ_IFIFO_CNT`, CP fence registers, and current-instruction registers provide the expected indicators for liveliness, backpressure, and drain state.
