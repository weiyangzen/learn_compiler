# Research: sources/linux/drivers/accel/habanalabs/include/gaudi/asic_reg/tpc5_cfg_regs.h

## Purpose
This header is an auto-generated MMIO register map for the Gaudi `TPC5_CFG` block. It serves the same role as the TPC4 configuration map, but for the TPC5 engine instance, exposing symbolic addresses for tensor descriptors, kernel launch state, execution control, debug facilities, and mirrored queue-manager-facing configuration banks.

## Important APIs/data structures
This file exports register-address macros rather than executable code.

Major register groups:
- `mmTPC5_CFG_KERNEL_TENSOR_<0..15>_*`: 16 tensor descriptor slots with low/high base addresses, padding value, tensor configuration, and five dimension size/stride pairs per tensor.
- `mmTPC5_CFG_KERNEL_SYNC_OBJECT_*`, `KERNEL_KERNEL_BASE_ADDRESS_*`, `KERNEL_TID_BASE_DIM_*`, `KERNEL_TID_SIZE_DIM_*`, `KERNEL_KERNEL_CONFIG`, `KERNEL_KERNEL_ID`: dispatch metadata and synchronization state.
- `mmTPC5_CFG_KERNEL_SRF_<0..31>`: scalar/register-file seed registers for kernel parameters.
- Execution and status registers: `ROUND_CSR`, `STATUS`, `TPC_CMD`, `TPC_EXECUTE`, `TPC_STALL`, `TPC_INTR_CAUSE`, `TPC_INTR_MASK`, `WQ_CREDITS`, `OPCODE_EXEC`.
- Fabric and addressing controls: `PROT`, `CFG_BASE_ADDRESS_HIGH`, `CFG_SUBTRACT_VALUE`, `SM_BASE_ADDRESS_HIGH`, `ARUSER_*`, `AWUSER_*`, `RD_RATE_LIMIT`, `WR_RATE_LIMIT`, `MSS_CONFIG`.
- LUT, debug, and observability registers: `LUT_FUNC{32,64,128,256}_BASE_ADDR_*`, `DBGMEM_*`, `TSB_*`, `WQ_*`, `IRQ_OCCOUPY_CNTR`.
- MBIST controls: `FUNC_MBIST_CNTRL`, `FUNC_MBIST_PAT`, `FUNC_MBIST_MEM_<0..9>`.
- Mirrored queue-manager descriptors and parameters: `mmTPC5_CFG_QM_TENSOR_<0..15>_*`, `QM_SYNC_OBJECT_*`, `QM_KERNEL_*`, and `QM_SRF_<0..31>`.

The address values differ from TPC4, but the internal shape and naming pattern are the same, which suggests per-instance replication of a shared hardware template.

## Control flow
There is no code path in the header itself. The implied usage sequence is:
1. Populate kernel or `QM_*` tensor slots with memory addresses and tensor shapes.
2. Set synchronization, kernel base address, thread-index bases/sizes, kernel config, ID, and SRF parameters.
3. Program interconnect and traffic attributes such as `ARUSER_*`, `AWUSER_*`, and bandwidth limits.
4. Launch or advance work using `TPC_CMD`, `TPC_EXECUTE`, or opcode-driven control registers.
5. Inspect status, interrupt, inflight, and debug registers to determine progress or failure.

## Dependencies
- Include guard `ASIC_REG_TPC5_CFG_REGS_H_`.
- Consumers need external definitions for field encoding and MMIO operations.
- The file depends on an out-of-band register generation process, as indicated by the auto-generated warning banner.

## Integration points
- TPC5 runtime/dispatch code can use the `KERNEL_*` register family for direct execution setup.
- Queue-manager integrated flows can target the `QM_*` mirrored bank when a scheduler owns dispatch staging.
- Interrupt handlers use `TPC_INTR_CAUSE`, `TPC_INTR_MASK`, and `STATUS`.
- Diagnostics and manufacturing-test flows use `DBGMEM_*` and `FUNC_MBIST_*`.
- Memory-system coordination code uses `MSS_CONFIG`, rate-limit, and AXI user-attribute registers.

## Risks
- This header alone cannot explain legal values, sequencing barriers, or side effects. Incorrect register programming remains easy despite descriptive names.
- The presence of both kernel and `QM_*` banks creates a risk of configuring one path and triggering the other.
- Copy-paste reuse across TPC instances is risky because the macro names and addresses are instance-specific even when semantically parallel.
- Manual changes are unsafe because the header is auto-generated.

## Test/build signals
- Build signal: successful inclusion confirms syntax only.
- Consistency signal: the repeated register families and sequential offsets suggest generator-backed correctness.
- Real validation requires external driver tests that exercise TPC5 tensor programming, launch, interrupts, debug memory reads/writes, and MBIST register access paths.
