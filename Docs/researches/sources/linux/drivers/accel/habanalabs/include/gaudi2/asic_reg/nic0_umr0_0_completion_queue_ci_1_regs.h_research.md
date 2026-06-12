# Research: sources/linux/drivers/accel/habanalabs/include/gaudi2/asic_reg/nic0_umr0_0_completion_queue_ci_1_regs.h

## Purpose
This header exposes a tiny completion-queue consumer-index window for `NIC0_UMR0_0`. It looks like a dedicated MMIO surface used by software to identify a completion queue and publish or inspect the consumer index for queue 1.

## Important APIs/Data Structures
There are only two register macros: `mmNIC0_UMR0_0_COMPLETION_QUEUE_CI_1_CQ_NUMBER` and `mmNIC0_UMR0_0_COMPLETION_QUEUE_CI_1_CQ_CONSUMER_INDEX`. The structure is therefore a two-field doorbell-style interface rather than a full queue descriptor.

## Control Flow
The implied flow is write the target CQ number, then write or read the consumer index to acknowledge completions. Because the block is so small, sequencing and semantics must be enforced by higher-level driver code and by the surrounding NIC completion-queue protocol.

## Dependencies
This header depends on the separate NIC queue-manager and UMR blocks to create and service the actual completion queue. It only provides the narrow CI aperture. It is also likely grouped with the doorbell header for adjacent MMIO interaction.

## Integration Points
Completion handling paths in the NIC driver integrate here when acknowledging work completion back to hardware. It is a natural companion to queue creation code elsewhere and to interrupt or polling loops that drain completions.

## Risks
The narrowness of the interface is itself a risk: if software targets the wrong CQ number or advances the consumer index incorrectly, completions can be lost or re-read. There is no visible validation state in this header, so correctness depends on external discipline.

## Test/Build Signals
Build-time signal is only successful inclusion. Runtime signal would be consistent completion draining, with consumer index updates matching the queue software model and no completion starvation or double-consumption.
