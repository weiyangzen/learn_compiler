# Research: sources/linux/drivers/accel/habanalabs/include/goya/asic_reg/tpc0_cfg_masks.h

## Purpose
This header contains the field definitions for the `TPC0_CFG` register block, which is the largest and richest configuration surface in this work item. It describes how software programs tensor descriptors, thread-index dimensions, scalar register files, kernel metadata, queue-manager mirrors, address-translation tags, and built-in memory test controls for TPC0.

## Important APIs/Data Structures
The file is dominated by repeated tensor-descriptor structures. For both `KERNEL_TENSOR_n` and `QM_TENSOR_n`, each descriptor has base address low/high, padding value, a `TENSOR_CONFIG` word with data type and dimension metadata, and five dimensions worth of size, stride, and base-offset fields. Additional structures include kernel TID base/size registers, `KERNEL_SRF_*` and `QM_SRF_*` scalar register files, `KERNEL_KERNEL_CONFIG` and `QM_KERNEL_CONFIG`, sync-object message fields, `ARUSER`/`AWUSER` ASID and MMBP fields, and `FUNC_MBIST_*` controls for memory self-test and failure capture.

## Control Flow
The implied flow is TPC program loading. Software first prepares tensors, scalar registers, kernel base addresses, and thread-index ranges, then writes execute-related or queue-manager-facing state so the TPC can consume the programmed kernel. After or during execution, sync-object fields support signaling to external logic, while MBIST controls form a separate manufacturing or diagnostic flow for validating local memories.

## Dependencies
Address-level use depends on `tpc0_cfg_regs.h`. Functional dependency is broad: this mask set assumes a TPC execution model, a queue manager that mirrors part of the TPC state, an MMU/ASID scheme, and tensor/kernels laid out in device memory according to the programmed descriptors.

## Integration Points
This file sits at the boundary between compiler/runtime-generated kernel metadata and low-level hardware programming. Tensor descriptors integrate with code generation, DMA or memory allocation, and runtime launch setup. `ARUSER`/`AWUSER` integrate with address translation, sync-object messaging integrates with scheduler or completion logic, and MBIST integrates with bring-up or manufacturing diagnostics.

## Risks
This header’s scale is the main risk. The tensor descriptors are repetitive, so indexing mistakes can redirect an entire operand or queue-manager mirror to the wrong buffer. Data type, valid-dimension mask, and last-dimension fields must match the actual kernel contract or execution can fail silently. The sync-object and `ARUSER`/`AWUSER` fields are also sensitive because they cross subsystem boundaries into synchronization and MMU behavior.

## Test/Build Signals
Build-time signal is successful macro expansion across a very large generated namespace. Runtime confidence comes from kernels observing the intended tensor layouts, queue-manager mirrors matching kernel-side descriptors, correct ASID-tagged memory access, expected sync-object writes, and MBIST completion/failure bits reflecting the actual health of local memories.
