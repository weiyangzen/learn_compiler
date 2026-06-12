# Research: sources/linux/drivers/accel/habanalabs/include/gaudi2/asic_reg/arc_farm_arc0_aux_masks.h

## Purpose
This auto-generated header provides bitfield masks and shifts for the Gaudi2 `ARC_FARM_ARC0_AUX` block, prototype `QMAN_ARC_AUX`. It gives semantic meaning to the ARC auxiliary control/status registers used for run/halt, reset, debug mode, address-region mapping, context selection, interrupts, and ECC/error reporting.

## Important APIs/data structures
There are no functions or structs, but the bitfield interface is extensive.

High-value field groups:
- Execution control: `RUN_HALT_REQ_*`, `RUN_HALT_ACK_*`, `ARC_RST_*`, `ARC_RST_REQ_*`, `WAKE_UP_EVENT_*`.
- Boot/debug: `RST_VEC_ADDR_*`, `DBG_MODE_*`, `CLUSTER_NUM_*`, `ARC_NUM_*`.
- Region mapping: `SRAM_*_ADDR`, `PCIE_*_ADDR`, `CFG_*_ADDR`, `HBM0..3_*_ADDR`, `HBM0..3_OFFSET`, `GENERAL_PURPOSE_*_ADDR`.
- AXI/cache behavior: `ARC_CBU_AWCACHE_OVR_*`, `ARC_LBU_AWCACHE_OVR_*`.
- Context and software interrupts: `CONTEXT_ID_*`, `CID_OFFSET_*`, `SW_INTR_*`, `IRQ_INTR_MASK_*`.
- Fault/interrupt state: `ARC_SEI_INTR_*`, `SEI_INTR_HALT_EN_*`, `ARC_REI_INTR_*`, `ARC_EXCPTN_CAUSE_*`.
- ECC/error reporting later in the file for DCCM, I-cache, D-cache, and terminate/bresp conditions.

## Control flow
This header is purely definitional, but it encodes the state machine for ARC control:
1. Software requests run or halt and polls acknowledgment bits.
2. Reset vector, debug mode, and reset bits are programmed before ARC execution starts.
3. Address windows for SRAM/CFG/HBM/PCIe/general regions are installed through paired LSB/MSB/offset fields.
4. Context IDs, software interrupts, and interrupt masks shape ARC execution and communication.
5. SEI/REI/ECC/error fields are read to diagnose faults or optionally halt on interrupt.

This is one of the more behavior-rich mask headers because the register names clearly imply a control protocol.

## Dependencies
Direct dependencies:
- None within the file.

Implicit dependencies:
- The matching register-address header `arc_farm_arc0_aux_regs.h`.
- ARC control firmware or host code that applies these masks to actual MMIO reads/writes.
- Common bitfield helpers in the surrounding codebase.

## Integration points
- ARC boot/halt/reset orchestration.
- ARC memory-region window programming.
- Interrupt and exception handling for the ARC core.
- ECC and bus termination diagnostics.

This file is the semantic companion to the AUX register-address header and to higher-level ARC region definitions.

## Risks
- The file is large and bitfield-dense, so using the wrong mask for the right register is an easy class of bug.
- Many fields control fundamental ARC liveness and address mapping; mistakes can prevent the ARC from booting or make its memory windows invalid.
- Since it is generated, downstream handwritten code must track regeneration carefully.

## Test/build signals
- Build-time errors can catch missing symbol references when callers use these masks.
- Runtime validation requires ARC boot tests, halt/resume tests, region-mapping checks, and ECC/error-path exercises.
- The systematic `SHIFT`/`MASK` pairing is a useful signal that this header is intended for standard bitfield composition patterns.

