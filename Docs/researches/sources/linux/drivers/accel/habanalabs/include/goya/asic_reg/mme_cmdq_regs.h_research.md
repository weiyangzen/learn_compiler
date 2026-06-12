# Research: sources/linux/drivers/accel/habanalabs/include/goya/asic_reg/mme_cmdq_regs.h

## Purpose
This header defines the MMIO register addresses for the `MME_CMDQ` hardware block. It is the address-level description of the command queue subsystem that feeds or manages MME work submission.

## Important APIs/data structures
The file exposes address macros only.

- `mmMME_CMDQ_GLBL_*`: global control, protection, error capture, secure/non-secure properties, and block status.
- `mmMME_CMDQ_CQ_*`: completion queue configuration, pointers, size, control, status, read-rate limiting, and FIFO count.
- `mmMME_CMDQ_CP_MSG_BASE*`: CP message base addresses.
- `mmMME_CMDQ_CP_LDMA_*`: offsets used by the command processor’s local DMA helper.
- `mmMME_CMDQ_CP_FENCE*`, `CP_STS`, `CP_CURRENT_INST_*`, `CP_BARRIER_CFG`, `CP_DBG_0`: synchronization, progress, barrier, and debug registers.
- `mmMME_CMDQ_CQ_BUF_ADDR` and `CQ_BUF_RDATA`: debug-style buffer inspection window.

## Control flow
The file itself has no runtime logic. The implied programming sequence is:

1. Enable and configure the command-queue sub-engines through global registers.
2. Program the completion queue pointers, size, control words, and optional rate limiting.
3. Set CP message bases and LDMA offsets so the command processor can emit messages or copies.
4. Observe status, fence counters, and current instruction registers during submission and recovery paths.

## Dependencies
- The bitfield companion `mme_cmdq_masks.h`.
- Driver MMIO access code that turns symbolic offsets into hardware reads/writes.
- The Goya `CMDQ` block implementation.

## Integration points
- Forms the register-address half of the MME command queue programming interface.
- Adjacent in layout and semantics to `mme_qm_regs.h`, but scoped specifically to the command queue block.
- Likely used by initialization, command submission, fence handling, and queue debug code within the HabanaLabs driver.

## Risks
- Address-only definitions provide no guard against writing malformed field values; correctness depends on the mask header and caller discipline.
- Because many names overlap conceptually with `MME_QM`, mixing the wrong regs/masks pair could produce subtle bugs.
- Auto-generated content should not be patched manually; regeneration is the durable source of truth.

## Test/build signals
- Build success validates symbol presence only.
- Hardware signals include successful queue bring-up, stable CQ pointers, progressing fence counters, and sensible `CP_CURRENT_INST_*` reads.
- Presence of debug and error-capture registers suggests the block is expected to be validated primarily through runtime telemetry rather than compile-time checks.
