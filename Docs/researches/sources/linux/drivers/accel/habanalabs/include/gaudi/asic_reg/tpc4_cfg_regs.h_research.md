# Research: sources/linux/drivers/accel/habanalabs/include/gaudi/asic_reg/tpc4_cfg_regs.h

## Purpose
This header is an auto-generated register map for the Gaudi `TPC4_CFG` block, identified in the file banner as a `TPC` prototype. Its purpose is to provide symbolic names for the memory-mapped configuration and status registers that software uses to program TPC4 work, including tensor descriptors, kernel launch metadata, execution control, debug memory access, and a mirrored `QM_*` programming window.

## Important APIs/data structures
There are no C functions or structs in this header. The usable API is the set of `#define` register-address macros.

Key register families:
- `mmTPC4_CFG_KERNEL_TENSOR_<0..15>_*`: 16 kernel tensor descriptor slots, each with base address low/high, padding, tensor config, and `DIM_<0..4>_{SIZE,STRIDE}` fields. This implies up to 5-D tensor layout programming per slot.
- `mmTPC4_CFG_KERNEL_SYNC_OBJECT_*`: synchronization message and address registers for kernel-side signaling.
- `mmTPC4_CFG_KERNEL_KERNEL_BASE_ADDRESS_*`, `KERNEL_TID_BASE_DIM_*`, `KERNEL_TID_SIZE_DIM_*`, `KERNEL_KERNEL_CONFIG`, `KERNEL_KERNEL_ID`: kernel image location, thread-index domain, and launch identity/configuration state.
- `mmTPC4_CFG_KERNEL_SRF_<0..31>`: 32 scalar/register-file seed values that likely provide per-dispatch parameters.
- Core control/status registers such as `ROUND_CSR`, `PROT`, `SEMAPHORE`, `VFLAGS`, `SFLAGS`, `STATUS`, `TPC_CMD`, `TPC_EXECUTE`, `TPC_STALL`, `TPC_INTR_CAUSE`, and `TPC_INTR_MASK`.
- Addressing and QoS controls such as `CFG_BASE_ADDRESS_HIGH`, `CFG_SUBTRACT_VALUE`, `SM_BASE_ADDRESS_HIGH`, `ARUSER_*`, `AWUSER_*`, `RD_RATE_LIMIT`, `WR_RATE_LIMIT`, and `MSS_CONFIG`.
- Lookup-table and debug facilities such as `LUT_FUNC{32,64,128,256}_BASE_ADDR_{LO,HI}` and `DBGMEM_{ADD,DATA_WR,DATA_RD,CTRL,RC}`.
- Activity/test counters and built-in self-test controls such as `TSB_INFLIGHT_CNTR`, `WQ_*_CNTR`, `IRQ_OCCOUPY_CNTR`, and `FUNC_MBIST_*`.
- `mmTPC4_CFG_QM_TENSOR_<0..15>_*`, `QM_SYNC_OBJECT_*`, `QM_KERNEL_*`, `QM_SRF_<0..31>`: a second descriptor bank that mirrors the kernel programming model for queue-manager mediated execution.

## Control flow
This file contains no executable control flow. The implied hardware programming sequence is:
1. Program tensor descriptors in `KERNEL_TENSOR_*` or `QM_TENSOR_*`, including base addresses, shape, and strides.
2. Program kernel metadata through `*_KERNEL_BASE_ADDRESS_*`, `*_TID_*`, `*_KERNEL_CONFIG`, `*_KERNEL_ID`, and `*_SRF_*`.
3. Configure access attributes and limits through `ARUSER_*`, `AWUSER_*`, `RD_RATE_LIMIT`, `WR_RATE_LIMIT`, `MSS_CONFIG`, and LUT base registers as needed.
4. Trigger or manage execution via `TPC_CMD`, `TPC_EXECUTE`, and possibly `OPCODE_EXEC`.
5. Observe `STATUS`, interrupt state, inflight counters, or debug memory registers for completion and diagnostics.

## Dependencies
Direct dependencies are minimal:
- Standard preprocessor inclusion via the include guard `ASIC_REG_TPC4_CFG_REGS_H_`.
- External driver code must provide MMIO read/write primitives and understand the semantic meaning of these offsets.
- The file declares itself auto-generated, so it depends on a register-description generation pipeline outside this source file.

## Integration points
Likely integration points, based strictly on symbol naming:
- Gaudi TPC execution code uses the `KERNEL_*` register family to stage direct TPC dispatches.
- Queue-manager submission paths can use the `QM_*` mirror region to hand the same programming model to a scheduling layer.
- Interrupt handling code consumes `TPC_INTR_CAUSE`, `TPC_INTR_MASK`, and `STATUS`.
- Debug/test flows use `DBGMEM_*` and `FUNC_MBIST_*`.
- Memory-attribute or interconnect code uses `ARUSER_*`, `AWUSER_*`, and rate-limit registers to align traffic behavior with the platform fabric.

## Risks
- The file is only an address map; it does not encode field widths, bit meanings, reset values, or ordering requirements. Misuse is easy if software assumes semantics not present here.
- Names indicate both direct kernel and `QM_*` mirrored programming windows. Mixing them incorrectly could program the wrong execution path.
- Address macros are specific to TPC4. Reusing code across TPC instances requires careful parameterization to avoid cross-engine writes.
- The auto-generated warning means manual edits would be overwritten and should not be treated as a stable customization point.

## Test/build signals
- Build signal: successful compilation mainly proves the header is syntactically valid and includable; there is no logic here to unit test directly.
- Research signal: the dense, contiguous address layout and repeated tensor/SRF families indicate machine-generated consistency, which reduces typo risk inside the header itself.
- Runtime validation would need external tests that write/read these registers through the driver and confirm TPC4 dispatch, interrupt delivery, debug-memory access, and MBIST observability.
