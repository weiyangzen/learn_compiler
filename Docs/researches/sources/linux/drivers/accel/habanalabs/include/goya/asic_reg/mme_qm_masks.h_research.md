# Research: sources/linux/drivers/accel/habanalabs/include/goya/asic_reg/mme_qm_masks.h

## Purpose
This auto-generated header provides bitfield definitions for the `MME_QM` block, prototype `QMAN`. It is the field-level contract for queue-manager programming around packet queues, completion queues, command-processor messaging, fences, and error handling.

## Important APIs/data structures
The file is entirely macro-based.

- `MME_QM_GLBL_*`: global enable, stop/flush, protection, error configuration, security properties, and overall status for PQF/CQF/CP/DMA engines.
- `MME_QM_PQ_*`: packet queue base, size, producer/consumer indices, configuration, ARUSER attributes, push descriptors, status, and read-rate limiting.
- `MME_QM_CQ_*`: completion queue configuration, pointer/size/control programming, status, rate limiting, and FIFO count.
- `MME_QM_CP_MSG_BASE*`, `CP_LDMA_*`: command-processor messaging and local DMA offsets.
- `MME_QM_CP_FENCE*`, `CP_STS`, `CP_CURRENT_INST_*`, `CP_BARRIER_CFG`, `CP_DBG_0`: synchronization and visibility into CP execution state.
- `MME_QM_PQ_BUF_*` and `CQ_BUF_*`: direct buffer inspection windows.

## Control flow
No code executes here. The expected caller flow is:

1. Configure global QMAN behavior and error policy.
2. Set up PQ and CQ ring locations, sizes, and flow-control limits.
3. Push work through `PQ_PUSH*` fields or by manipulating producer indices.
4. Monitor CQ, CP, and fence status to determine completion and backpressure.

## Dependencies
- The matching address map in `mme_qm_regs.h`.
- MMIO access and queue-management logic elsewhere in the driver.
- Shared queue-manager hardware semantics that likely also inform `mme_cmdq_*`.

## Integration points
- Used by submission-path code for MME queue management.
- Mirrors `mme_cmdq_masks.h` for global/CQ/CP functionality while adding the PQ-specific front-end used by `QMAN`.
- Interacts with interrupt handling, secure-context tagging, and DMA-assisted command processing.

## Risks
- Misprogramming PQ/CQ credit and inflight limits can deadlock submission or completion handling.
- The similarity between QM and CMDQ field families increases the risk of pairing a mask header with the wrong address header.
- There are no type-safe helpers; all packing responsibility remains in the caller.
- Auto-generated content should not be manually normalized or renamed.

## Test/build signals
- Build signal: queue-management code compiles against the declared macro set.
- Runtime signal: producer/consumer movement, CQ status, CP readiness bits, and fence counts expose whether queue programming is correct.
- The presence of extensive status and buffer-inspection registers suggests expected dependence on live hardware debug rather than unit-only validation.
