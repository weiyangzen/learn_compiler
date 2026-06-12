# Research: sources/linux/drivers/accel/habanalabs/include/goya/asic_reg/mme_qm_regs.h

## Purpose
This header defines the register addresses for the `MME_QM` queue-manager block. It is the MMIO map used to configure and observe the queue-management hardware that fronts MME work submission and completion.

## Important APIs/data structures
The file provides symbolic register offsets only.

- `mmMME_QM_GLBL_*`: global enable, protection, error capture, secure properties, and block status.
- `mmMME_QM_PQ_*`: packet queue base/size, producer-consumer indices, queue configuration, push registers, status, and rate limiting.
- `mmMME_QM_CQ_*`: completion queue registers for address, size, control, status, and rate limiting.
- `mmMME_QM_CP_MSG_BASE*`, `CP_LDMA_*`, `CP_FENCE*`, `CP_STS`, `CP_CURRENT_INST_*`, `CP_BARRIER_CFG`, `CP_DBG_0`: command-processor support and synchronization state.
- `mmMME_QM_PQ_BUF_*` and `CQ_BUF_*`: inspection windows into queue buffers.

## Control flow
The file itself is declarative. It supports a typical operational flow of:

1. Enabling and configuring the queue manager globally.
2. Programming PQ/CQ ring buffers and flow-control parameters.
3. Submitting work through PQ push/state registers.
4. Tracking completion, DMA activity, and fence progression through CQ/CP status registers.

## Dependencies
- Semantic companion `mme_qm_masks.h`.
- Driver-side MMIO helpers and queue submission logic.
- The underlying Goya QMAN implementation.

## Integration points
- Core register map for the MME queue submission path in the HabanaLabs driver.
- Shares a substantial register schema with `mme_cmdq_regs.h`, implying reused IP blocks with different roles or attachment points.
- Sits upstream of core MME execution, since successful queue programming is required before `MME` descriptors can run.

## Risks
- Mixing this address map with `MME_CMDQ` masks or vice versa is a plausible maintenance error because the symbol families are structurally similar.
- Address-only definitions do not constrain field packing or sequencing.
- Queue register bugs are often runtime-only and may manifest as hangs or silent non-progress rather than explicit faults.
- Auto-generated provenance means local edits are not the right long-term fix path.

## Test/build signals
- Compile-time validation covers macro spelling only.
- Runtime evidence includes advancing PQ/CQ indices, valid buffer reads, and coherent CP/fence status.
- The dense debug surface implies hardware or integration testing is the real validation path for this file.
