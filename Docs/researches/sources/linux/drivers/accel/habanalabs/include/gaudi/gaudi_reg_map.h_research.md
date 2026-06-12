# Research: sources/linux/drivers/accel/habanalabs/include/gaudi/gaudi_reg_map.h

## Purpose
This header provides semantic aliases for selected PSOC scratchpad and cold-reset registers. It maps generic driver concepts like hardware state, firmware version offsets, host interrupt polling registers, and update commands onto underlying generated PSOC register symbols.

## Important APIs/data structures
There are no functions or structs. The interface is a set of aliasing macros:
- Hardware/interrupt scratchpad aliases such as `mmHW_STATE`, `mmGIC_HOST_PI_UPD_IRQ_POLL_REG`, `mmGIC_TPC_QM_IRQ_CTRL_POLL_REG`, `mmGIC_MME_QM_IRQ_CTRL_POLL_REG`, `mmGIC_DMA_QM_IRQ_CTRL_POLL_REG`, `mmGIC_NIC_QM_IRQ_CTRL_POLL_REG`, `mmGIC_DMA_CR_IRQ_CTRL_POLL_REG`, `mmGIC_HOST_HALT_IRQ_POLL_REG`, `mmGIC_HOST_INTS_IRQ_POLL_REG`.
- Boot and firmware metadata aliases like `mmCPU_BOOT_DEV_STS0`, `mmCPU_BOOT_DEV_STS1`, `mmFUSE_VER_OFFSET`, `mmPREBOOT_VER_OFFSET`, `mmUBOOT_VER_OFFSET`, `mmBTL_ID`.
- Command/update/reset aliases such as `mmCPU_CMD_STATUS_TO_HOST`, `mmUPD_STS`, `mmUPD_CMD`, `mmPREBOOT_PCIE_EN`, `mmCOLD_RST_DATA`, `mmUPD_PENDING_STS`.

## Control flow
No code is present, but the alias set implies a control-plane flow:
1. Boot code and firmware exchange status through scratchpad locations.
2. Interrupt-polling code reads the GIC-related aliases.
3. Update logic writes `mmUPD_CMD` and reads `mmUPD_STS` or `mmUPD_PENDING_STS`.
4. Reset and preboot sequencing use `mmPREBOOT_PCIE_EN` and `mmCOLD_RST_DATA`.

## Dependencies
Direct dependencies:
- The file assumes the underlying PSOC register symbols such as `mmPSOC_GLOBAL_CONF_SCRATCHPAD_*` are available from other included generated headers.

Implicit dependencies:
- Firmware/PSOC code using the same scratchpad convention.
- Driver boot/update/reset code that prefers semantic names over raw scratchpad indices.

## Integration points
- Firmware boot status handling.
- Host interrupt polling and doorbell observation.
- Device update flow.
- Cold-reset state tracking.

This file is essentially a naming adapter that makes scratchpad usage legible in higher-level code.

## Risks
- Because it is alias-only, any mismatch in the underlying PSOC scratchpad layout would affect many control-plane paths at once.
- The semantic names can obscure the fact that all of these share a single scratchpad mechanism, so accidental reuse or overwriting is a risk outside this file.
- There is no type safety or namespace isolation; everything remains raw MMIO addresses.

## Test/build signals
- Compile-time validation is limited to confirming the underlying `mmPSOC_*` symbols exist.
- Runtime confidence comes from successful firmware boot, interrupt polling, update sequencing, and reset flows.
- The file improves readability substantially, which is itself a maintenance signal for control-plane code.

