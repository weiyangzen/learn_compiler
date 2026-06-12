# Research: sources/linux/drivers/accel/habanalabs/include/gaudi2/asic_reg/nic0_qm0_regs.h

## Purpose
This header publishes the full register map for the `NIC0_QM0` queue manager (`QMAN`) block. It covers global control, producer and completion queues, command processor state, fence and barrier machinery, and a large set of status/debug counters.

## Important APIs/Data Structures
The file is a flat macro catalog, but the names reveal several logical structures: `GLBL_*` registers for block-wide configuration and error routing; `PQ_*` arrays for producer queue bases, sizes, producer/consumer indices, and per-queue status; `CQ_*` arrays for completion queue pointers, sizes, control, and FIFO state; `CP_*` registers for command processor message bases, fences, barriers, current instruction tracking, and status; and later debug/performance registers for queue occupancy and execution state.

## Control Flow
The implied flow is a queue-manager setup sequence. Driver code first programs `GLBL_CFG*` and protection/error settings, then lays out producer queues via `PQ_BASE_*`, `PQ_SIZE_*`, and queue config registers, then configures completion queues through `CQ_PTR_*`, `CQ_TSIZE_*`, and `CQ_CTL_*`. Command-processor work is coordinated through `CP_MSG_BASE*`, fence counters/data, barrier config, and instruction/status registers. Runtime operation then advances via producer indices, completion queue consumption, and status/error polling.

## Dependencies
This header stands next to `nic0_qm0_cgm_regs.h` for clock gating and `nic0_qm_arc_aux0_regs.h` for the local ARC control plane. It is part of the Gaudi2 NIC register namespace and is usually consumed through the umbrella `gaudi2_regs.h`.

## Integration Points
Any driver path that submits work to NIC0 through the queue manager integrates here: queue creation, doorbell-like producer updates, completion handling, fence synchronization, and error servicing. The ARC auxiliary block and separate UMR doorbell/CQ CI headers are nearby integration points for firmware-assisted queue operation.

## Risks
This is a dense, array-heavy register block, so off-by-one queue indexing and confusing PQ/CQ/CP families are real hazards. Misprogrammed base/size registers can redirect DMA or completion traffic to invalid memory. The presence of many sticky error/status registers also means software must clear and sample them carefully to avoid false diagnosis or missed faults.

## Test/Build Signals
Compile-time confidence comes from successful macro expansion and header inclusion. Runtime signals would be sane queue bring-up, advancing `PQ_PI_*` and `CQ_*` state, meaningful `CP_STS_*`/current-instruction reads, and absence of `GLBL_ERR_STS_*` escalation during queue traffic.
