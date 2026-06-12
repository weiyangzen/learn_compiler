# Research: sources/linux/drivers/accel/habanalabs/include/goya/asic_reg/dma_qm_3_regs.h

## Purpose
This header exposes DMA queue-manager instance 3. It is the scheduler/control front end associated with the DMA complex located around the `0x418000` register base.

## Important APIs/data structures
The file provides `mmDMA_QM_3_*` offsets for global configuration and status, PQ and CQ ring management, queue throttling, command-processor message base and LDMA offset registers, fence data and counters, command-processor status and debug state, and debug-buffer read windows.

## Control flow
Instance 3 follows the same operational pattern as the rest of the DMA QMAN family. Software configures and enables the global block, prepares PQ/CQ rings, submits work through queue pointers or push registers, lets CP translate queued commands into DMA programming writes, and checks status/fence state when stopping or debugging the engine.

## Dependencies
The file’s field semantics are not local; they come from the shared instance-0 mask definitions and the combined DMA helper macros in `goya_masks.h`. `goya_blocks.h` ties the block to `mmDMA_QM_3_BASE` and shows that it sits adjacent to `DMA_CH_3`, which is useful context for integration even though the two headers stay decoupled.

## Integration points
The strongest integration point in this subset is adjacency to `dma_ch_3_regs.h`: this QMAN instance is immediately followed by DMA channel 3 in the memory map, and its CP LDMA offset registers are the path by which queue-managed commands can target channel registers. It is also included by `goya_regs.h`.

## Risks
The adjacency of QMAN and channel blocks can encourage brittle arithmetic assumptions instead of using named constants. Because instance-3 semantics are inferred from shared templates, any future hardware deviation would be hard to detect if code blindly reuses instance-0 field encodings.

## Test/build signals
Build signals are successful inclusion and consistency with the global DMA helper macros. Runtime signals are the same as the other QMAN instances: idle/stop/error bits in `GLBL_STS*`, queue credit and inflight counters, `CQ_IFIFO_CNT`, and CP fence/current-instruction readback.
