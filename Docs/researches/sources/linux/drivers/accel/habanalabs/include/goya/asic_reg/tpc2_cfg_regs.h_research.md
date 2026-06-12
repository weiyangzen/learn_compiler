# Research: sources/linux/drivers/accel/habanalabs/include/goya/asic_reg/tpc2_cfg_regs.h

## Purpose
This header is the full MMIO register map for the `TPC2_CFG` programming surface. It provides the per-instance addresses used to describe tensor operands, kernel image location, thread-index dimensions, scalar register file contents, execution flags, mirrored queue-manager descriptors, and MBIST-related controls for the third TPC instance in this numbering scheme.

## Important APIs/Data Structures
The structure matches the TPC1 configuration block closely. `mmTPC2_CFG_KERNEL_TENSOR_0_*` through `KERNEL_TENSOR_7_*` define eight kernel-visible tensor descriptors with five dimension triplets each. `KERNEL_KERNEL_BASE_ADDRESS_*`, `KERNEL_TID_BASE_DIM_*`, `KERNEL_TID_SIZE_DIM_*`, and `KERNEL_SRF_0`-`KERNEL_SRF_31` define the executable kernel context. Mid-block control/status registers include `KERNEL_KERNEL_CONFIG`, `KERNEL_SYNC_OBJECT_MESSAGE`, `ROUND_CSR`, `TBUF_BASE_ADDR_*`, `SEMAPHORE`, `VFLAGS`, `SFLAGS`, `LFSR_POLYNOM`, `STATUS`, `CFG_BASE_ADDRESS_HIGH`, `CFG_SUBTRACT_VALUE`, and `SM_BASE_ADDRESS_*`. The second half mirrors descriptor state in `QM_TENSOR_*`, `QM_KERNEL_*`, `ARUSER`, `AWUSER`, and `FUNC_MBIST_*`.

## Control Flow
The implied programming order is the same as other TPC configuration banks: populate tensor descriptors and kernel state, write execution and synchronization registers, hand off or mirror the state into the queue-manager-visible region, then inspect status or special-purpose control areas. The presence of a full `QM_*` mirror indicates that the configuration block is not only a passive descriptor store but part of the queue-fed launch path.

## Dependencies
Useful consumption of these addresses depends on external field definitions and on launch code that knows how to map high-level tensor and kernel metadata onto the flat register table. It also depends on correct instance routing so TPC2 configuration writes do not target TPC1 or TPC3.

## Integration Points
`TPC2_CFG` is a central integration surface for TPC2 kernel dispatch. It connects scheduler metadata, memory allocation for tensors and scratch buffers, synchronization-object signaling, queue-manager handoff, and factory/debug test flows through MBIST.

## Risks
The risks are mostly structural: the table is long, repetitive, and only weakly self-describing, so wrong tensor-slot or wrong-dimension writes are easy to make. The duplicated `KERNEL_*` and `QM_*` descriptor banks are another hazard because software must keep the two views conceptually aligned even though the addresses are distinct.

## Test/Build Signals
This file contributes only macros, so build validation is minimal. Internally, it has strong pattern signals: fixed-size tensor descriptor repetition for eight tensors, a complete five-dimension layout, a contiguous `QM_*` mirror, and a clear tail into AR/AW user attributes plus MBIST registers.
