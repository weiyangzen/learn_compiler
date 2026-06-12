# Research: sources/linux/drivers/accel/habanalabs/include/goya/asic_reg/tpc2_qm_regs.h

## Purpose
This file defines the MMIO offsets for the `TPC2_QM` queue manager. It is the TPC2-specific address map for producer queue submission, completion tracking, command-processor interaction, and raw queue-buffer inspection.

## Important APIs/Data Structures
The useful register families are `mmTPC2_QM_GLBL_*` for global queue-manager state; `PQ_*` for producer queue base, indices, push descriptors, status, and rate limits; `CQ_*` for completion queue pointer/size/control/status and rate limits; `CP_MSG_BASE*`, `CP_LDMA_*`, `CP_FENCE*`, `CP_STS`, `CP_CURRENT_INST_*`, and `CP_BARRIER_CFG` for CP-side sequencing; and `PQ_BUF_*` and `CQ_BUF_*` for direct queue-memory inspection.

## Control Flow
The map implies a producer/completion queue lifecycle. Software configures the block globally, sets up PQ storage and pushes descriptors, watches CQ and CP state while work is in flight, and falls back to the raw buffer windows when software-visible indices are insufficient to explain a queue anomaly. The ordering is almost identical to the other TPC queue-manager instances, which is valuable for shared driver code.

## Dependencies
This header depends on external bitfield definitions for the QMAN prototype and on surrounding MMIO helper code. It is also tightly coupled to the TPC2 configuration and scheduling path, because the queue manager only makes sense when paired with correctly formed descriptors and completions for this instance.

## Integration Points
The block integrates with TPC2 work dispatch, queue-backed synchronization, completion harvesting, and low-level debug support. It is a software-to-hardware contract point between host scheduling logic and the TPC2 execution pipeline.

## Risks
The major risks are identical to other queue-manager maps: confusing QMAN with CMDQ, confusing PQ and CQ sub-blocks, or mixing up TPC instances. Because the map is heavily repetitive and flat, subtle base-address mistakes can still look plausible during review.

## Test/Build Signals
Build-time validation is shallow. Internally, the address layout is consistent and patterned, with global state at `0xE88000`, PQ at `0xE88060`, CQ at `0xE880B0`, CP at `0xE88120`, and queue-buffer readback windows at `0xE88300` onward.
