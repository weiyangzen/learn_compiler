# Research: sources/linux/drivers/accel/habanalabs/include/goya/asic_reg/tpc3_cfg_regs.h

## Purpose
This auto-generated header is the full configuration-space address map for `TPC3_CFG`. It gives the register locations used to describe kernel tensors, kernel image and thread-index geometry, scalar register file state, execution flags, queue-manager-visible mirrored descriptors, protocol user attributes, and MBIST controls for TPC3.

## Important APIs/Data Structures
The main data structures are repeated register families. `mmTPC3_CFG_KERNEL_TENSOR_0_*` through `KERNEL_TENSOR_7_*` describe eight tensor operands, each with base addresses, padding, config, and five dimension size/stride/base-offset triplets. `KERNEL_KERNEL_BASE_ADDRESS_*`, `KERNEL_TID_BASE_DIM_*`, `KERNEL_TID_SIZE_DIM_*`, and `KERNEL_SRF_0`-`KERNEL_SRF_31` describe execution context. Mid-range control/status registers include `KERNEL_KERNEL_CONFIG`, `KERNEL_SYNC_OBJECT_MESSAGE`, `ROUND_CSR`, scratch-buffer and flag registers, `STATUS`, `CFG_*`, and `SM_BASE_ADDRESS_*`. The latter half mirrors launch metadata as `QM_TENSOR_*`, `QM_KERNEL_*`, `ARUSER`, `AWUSER`, and `FUNC_MBIST_*`.

## Control Flow
The layout suggests a two-stage programming model: first populate kernel-owned descriptors and execution state, then expose a mirrored queue-manager view for dispatch and monitoring. The final protocol-user and MBIST registers imply that the block also owns bus-attribute and test hooks beyond ordinary kernel launch metadata. There is no runtime logic in the file, but the grouping strongly reflects that lifecycle.

## Dependencies
The header depends on external field-level definitions and on queue-manager or scheduler code that knows how to fill these raw slots. It is also coupled to the TPC3 instance specifically; the same register families exist for TPC1 and TPC2 at different base ranges, so callers must not derive addresses by assumption.

## Integration Points
This register bank is central to TPC3 kernel dispatch. It integrates with host-side tensor metadata, scratch-buffer setup, synchronization-object messaging, queue-manager consumption of mirrored descriptors, and hardware test/debug facilities through the MBIST region.

## Risks
The wide repeated tensor and `QM_*` banks make indexing mistakes the major risk. There is also a conceptual risk in the file’s minimal semantics: addresses alone do not explain which registers must be coherent across the kernel-visible and queue-manager-visible halves, so higher-level code has to enforce that discipline.

## Test/Build Signals
Build coverage is macro inclusion only. Internally, the file shows strong structural regularity: eight tensors, five dimensions per tensor, a full `QM_*` mirror, explicit `ARUSER`/`AWUSER` hooks, and a bounded MBIST tail ending at `FUNC_MBIST_MEM_9`.
