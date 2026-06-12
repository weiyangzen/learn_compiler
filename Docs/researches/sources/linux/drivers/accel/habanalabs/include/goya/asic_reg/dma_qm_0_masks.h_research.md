# Research: sources/linux/drivers/accel/habanalabs/include/goya/asic_reg/dma_qm_0_masks.h

## Purpose
This header defines the bitfield layout for DMA queue-manager instance 0. It is the richest mask file in this subset because it covers global queue-manager enable/stop/protection state, producer and completion queues, and the command-processor control plane that can drive DMA work.

## Important APIs/data structures
The file exports `DMA_QM_0_*_SHIFT` and `DMA_QM_0_*_MASK` macros. Important groups are global enable/stop/protection/error bits, secure and non-secure ASID/MMBP properties, PQ and CQ ring configuration fields, push descriptors (`PUSH0..PUSH3`), queue credit and inflight counters, per-queue read rate-limit fields, command-processor message-base registers, LDMA offset registers, fence counters/data, command-processor status bits, barrier configuration, and buffer debug accessors.

## Control flow
The masks imply a layered software flow. First, global configuration enables PQF, CQF, CP, and DMA paths and selects protection/error behavior. Then software configures the producer queue and completion queue rings, pushes work into PQ or CQ descriptors, and optionally programs command-processor message bases and LDMA offsets so CP instructions can materialize DMA work. Status, idle, and fence fields close the loop.

## Dependencies
These bit definitions pair with `dma_qm_0_regs.h` offsets and are also consumed indirectly by `goya_masks.h`, which builds higher-level helpers such as `QMAN_DMA_ENABLE`, `QMAN_DMA_STOP`, `QMAN_DMA_ERR_MSG_EN`, and `DMA_QM_IDLE_MASK` from the instance-0 fields.

## Integration points
The file integrates with all DMA channel headers because the command-processor LDMA offsets are the bridge between queue-managed command streams and channel registers. It also sets the template used by the other DMA QM instances, which reuse the same layout at different bases.

## Risks
This is a low-level ABI surface. Incorrect shift/mask usage can enable the wrong sub-block or mis-size queue credits. Because `goya_masks.h` uses instance-0 field names as canonical definitions for combined DMA helpers, any divergence between instance 0 and later instances would be especially risky.

## Test/build signals
Strong build signals include successful use in `goya_masks.h` and absence of undefined macro errors. Runtime signals include `GLBL_STS0/1`, PQ/CQ status counters, CP fence counters, and `CP_STS`, which together reveal whether queues are enabled, idle, stopped, inflight, or faulting.
