# Research: sources/linux/drivers/accel/habanalabs/include/gaudi/asic_reg/tpc6_cfg_regs.h

## Purpose
This header is the auto-generated MMIO register definition file for Gaudi `TPC6_CFG`. It names the configuration-space offsets for the TPC6 engine, covering direct kernel descriptor programming, execution control, synchronization, debug/test registers, and a mirrored queue-manager-oriented programming bank.

## Important APIs/data structures
This file exposes only macro-based register constants.

Important register families:
- `mmTPC6_CFG_KERNEL_TENSOR_<0..15>_*`: 16 tensor descriptors, each with low/high base addresses, padding, tensor config, and five dimension size/stride pairs.
- `mmTPC6_CFG_KERNEL_SYNC_OBJECT_*`, `KERNEL_KERNEL_BASE_ADDRESS_*`, `KERNEL_TID_BASE_DIM_*`, `KERNEL_TID_SIZE_DIM_*`, `KERNEL_KERNEL_CONFIG`, `KERNEL_KERNEL_ID`: kernel-dispatch metadata and synchronization endpoints.
- `mmTPC6_CFG_KERNEL_SRF_<0..31>`: 32 scalar parameter registers.
- Execution control/status: `ROUND_CSR`, `STATUS`, `TPC_CMD`, `TPC_EXECUTE`, `TPC_STALL`, `TPC_INTR_CAUSE`, `TPC_INTR_MASK`, `SEMAPHORE`, `VFLAGS`, `SFLAGS`, `OPCODE_EXEC`.
- Memory-system and traffic-control registers: `PROT`, `CFG_BASE_ADDRESS_HIGH`, `CFG_SUBTRACT_VALUE`, `SM_BASE_ADDRESS_HIGH`, `ICACHE_BASE_ADDERESS_*`, `RD_RATE_LIMIT`, `WR_RATE_LIMIT`, `MSS_CONFIG`, `ARUSER_*`, `AWUSER_*`.
- LUT and diagnostics: `LUT_FUNC{32,64,128,256}_BASE_ADDR_*`, `DBGMEM_*`, `TSB_CFG*`, `TSB_INFLIGHT_CNTR`, `WQ_*_CNTR`, `IRQ_OCCOUPY_CNTR`.
- MBIST support: `FUNC_MBIST_CNTRL`, `FUNC_MBIST_PAT`, `FUNC_MBIST_MEM_<0..9>`.
- Queue-manager mirror bank: `mmTPC6_CFG_QM_TENSOR_<0..15>_*`, `QM_SYNC_OBJECT_*`, `QM_KERNEL_*`, `QM_SRF_<0..31>`.

The structure mirrors TPC4/TPC5 closely, with the main per-file distinction being the TPC6-specific address range and macro prefix.

## Control flow
The file has no executable code. The implied configuration flow is:
1. Write tensor descriptors for either direct kernel execution or the mirrored `QM_*` bank.
2. Provide kernel image address, thread-index domain, kernel config/ID, and SRF values.
3. Configure protection bits, memory attributes, rate limits, and LUT/debug support if required.
4. Start or control execution through `TPC_CMD`, `TPC_EXECUTE`, and related control registers.
5. Poll `STATUS`, interrupt state, work-queue counters, and debug-memory windows for completion and diagnosis.

## Dependencies
- Include guard `ASIC_REG_TPC6_CFG_REGS_H_`.
- External code must interpret bitfields and perform actual MMIO reads/writes.
- The header is generated from external hardware metadata rather than manually authored logic.

## Integration points
- Direct TPC6 dispatch programming uses the `KERNEL_*` families.
- Scheduler-driven flows can target the mirrored `QM_*` register bank.
- Debug and bring-up code integrates with `DBGMEM_*`, `TSB_*`, and `FUNC_MBIST_*`.
- Interrupt/status monitoring integrates with `TPC_INTR_*`, `STATUS`, and the inflight counters.
- Memory fabric tuning integrates with `ARUSER_*`, `AWUSER_*`, `RD_RATE_LIMIT`, `WR_RATE_LIMIT`, and `MSS_CONFIG`.

## Risks
- There are no field masks or comments describing legal values, so semantic misuse remains the dominant risk.
- Kernel and `QM_*` descriptor banks are structurally similar enough to confuse code review and maintenance.
- Per-instance duplication across TPC4/TPC5/TPC6 means generic helper code must isolate the instance-specific macro namespace carefully.
- Auto-generated files are not appropriate edit points and may be regenerated without preserving manual changes.

## Test/build signals
- Build signal: compilation verifies only that the macro names are valid and the include guard is correct.
- Structural signal: contiguous register ranges and repeated descriptor patterns suggest generator consistency.
- Runtime verification would come from external tests that configure TPC6 work, confirm execution, inspect interrupt/status transitions, and validate debug-memory and MBIST register accessibility.
