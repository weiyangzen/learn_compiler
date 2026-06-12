# Research: sources/linux/drivers/accel/habanalabs/include/gaudi2/asic_reg/arc_farm_arc0_aux_regs.h

## Purpose
This auto-generated header defines the MMIO addresses for the Gaudi2 `ARC_FARM_ARC0_AUX` register block, prototype `QMAN_ARC_AUX`. It is the address counterpart to the AUX mask header and exposes the control/status register map needed to boot, stop, configure, and inspect ARC farm instance 0.

## Important APIs/data structures
There are no functions or structs. Important register groups include:
- ARC execution control: `RUN_HALT_REQ`, `RUN_HALT_ACK`, `RST_VEC_ADDR`, `DBG_MODE`, `ARC_RST`, `ARC_RST_REQ`, `WAKE_UP_EVENT`.
- Topology/identity: `CLUSTER_NUM`, `ARC_NUM`, `DCCM_SYS_ADDR_BASE`.
- Region mapping: `SRAM_LSB/MSB_ADDR`, `PCIE_LSB/MSB_ADDR`, `CFG_LSB/MSB_ADDR`, `HBM0..3_LSB/MSB_ADDR`, `HBM0..3_OFFSET`, `GENERAL_PURPOSE_LSB/MSB_ADDR_*`.
- Context/software interrupt state: `CONTEXT_ID_0..7`, `CID_OFFSET_0..7`, `SW_INTR_0..15`, `IRQ_INTR_MASK_0..1`.
- Fault and exception handling: `ARC_SEI_INTR_STS/CLR/MASK`, `ARC_EXCPTN_CAUSE`, `SEI_INTR_HALT_EN`, `ARC_SEI_INTR_HALT_MASK`, `QMAN_SEI_INTR_HALT_MASK`, `ARC_REI_INTR_STS/CLR/MASK`.
- ECC and bus error registers: DCCM/I-cache/D-cache ECC error address/syndrome registers and LBW terminate/bresp status at the tail.

## Control flow
There is no in-file logic, but the register ordering outlines a concrete control sequence:
1. Program reset vector, debug mode, and region windows.
2. Optionally configure context IDs and software interrupts.
3. Release reset and issue run requests.
4. Poll `RUN_HALT_ACK` and later inspect SEI/REI/ECC registers for failures.

The presence of both configuration and diagnostic registers in one block makes this a central ARC lifecycle register map.

## Dependencies
Direct dependencies:
- None beyond the preprocessor.

Implicit dependencies:
- Matching field definitions from `arc_farm_arc0_aux_masks.h`.
- ARC management code using MMIO helpers.
- Higher-level Gaudi2 ARC topology and firmware code.

## Integration points
- ARC bootstrapping and reset sequencing.
- ARC memory-region aperture installation.
- Interrupt/exception handling and health monitoring.
- Debug and ECC diagnostics.

## Risks
- Address-only headers do not protect against using the wrong bitfield semantics; callers need the companion mask header.
- The block mixes write-only control, read-only status, and error registers, so accidental writes to diagnostic registers are a plausible misuse risk in external code.
- Per-instance specificity means this map should not be generalized blindly across ARC instances without confirming identical layout.

## Test/build signals
- Build validation is limited to successful inclusion.
- Effective runtime signals include ARC bring-up, run/halt transition tests, and synthetic fault handling that reads the status and syndrome registers.
- The clean grouping of registers suggests initialization code can be table-driven, but that is not enforced here.

