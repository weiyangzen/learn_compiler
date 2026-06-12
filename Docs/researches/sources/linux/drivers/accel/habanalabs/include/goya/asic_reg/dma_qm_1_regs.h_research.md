# Research: sources/linux/drivers/accel/habanalabs/include/goya/asic_reg/dma_qm_1_regs.h

## Purpose
This header defines DMA queue-manager instance 1. It is the same QMAN prototype as instance 0, replicated at a new base address for a second DMA engine complex.

## Important APIs/data structures
The file exports `mmDMA_QM_1_*` constants for global configuration, PQ and CQ ring management, command-processor message-base and LDMA-offset programming, fence state, command-processor status, and PQ/CQ debug-buffer access. The register names and ordering mirror instance 0 exactly.

## Control flow
The control flow is identical to the other DMA QMAN instances: enable the sub-blocks, configure PQ/CQ rings, enqueue work, optionally use the command processor to materialize DMA programming sequences, and observe idle/error/fence state. The only practical difference is the address range, starting at `0x408000`.

## Dependencies
Although this instance has no dedicated mask file in the listed subset, it implicitly depends on the instance-0 mask layout because `goya_masks.h` aliases common stop semantics across DMA QMAN instances and the hardware layout is structurally identical. `goya_blocks.h` identifies the block with `mmDMA_QM_1_BASE`, `DMA_QM_1_MAX_OFFSET`, and `DMA_QM_1_SECTION`.

## Integration points
Instance 1 integrates with the wider DMA subsystem exactly as instance 0 does, but it likely targets a distinct DMA channel path or scheduler lane. It is aggregated by `goya_regs.h` and participates in the common DMA enable/stop model defined in `goya_masks.h`.

## Risks
The main risk is assuming instance-specific semantic differences that are not present in the register layout, or the reverse: forgetting that base address selection is what distinguishes QMAN instances in code. Reusing instance-0 helper code is correct only if the caller substitutes instance-1 register addresses consistently.

## Test/build signals
Build signals are straightforward macro resolution via `goya_regs.h`. Runtime signals mirror instance 0: `GLBL_STS0/1`, PQ/CQ counters, `CQ_IFIFO_CNT`, fence counts, and CP current-instruction state are the available checkpoints for correct queue scheduling and command execution.
