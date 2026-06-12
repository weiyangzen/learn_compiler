# Research: sources/linux/drivers/accel/habanalabs/include/gaudi2/asic_reg/pdma0_qm_arc_aux_regs.h

## Purpose
This header defines the auxiliary ARC-control block for the `PDMA0_QM` queue manager. It is the PDMA analogue of the NIC queue-manager ARC auxiliary header, exposing reset, boot, memory-window, interrupt, queue-shadow, and bus-override controls for the embedded ARC.

## Important APIs/Data Structures
Important groups include ARC lifecycle registers (`RUN_HALT_REQ`, `RUN_HALT_ACK`, `RST_VEC_ADDR`, `ARC_RST*`), address windows for SRAM/PCIe/CFG/HBM, context and CID arrays, software interrupt and IRQ mask registers, SEI/REI and ECC status, `CBU_*` and `LBU_*` AXI override groups, `DCCM_QUEUE_*` arrays for internal queue base/size/PI/CI/push/occupancy state, shadow CQ registers, and LBW/CBU fork-window configuration.

## Control Flow
Host code can halt/reset the ARC, program its memory map and queue backing state, configure interrupts and AXI overrides, then release it to manage the PDMA queue manager. Runtime servicing may inspect DCCM queue health, shadow completion indices, ECC status, or inject software interrupts during recovery/debug flows.

## Dependencies
This file complements the PDMA queue-manager and core headers. It is structurally similar to `nic0_qm_arc_aux0_regs.h`, but it operates in the PDMA queue-manager domain. It is also included by `gaudi2_regs.h`.

## Integration Points
Firmware boot, queue-manager recovery, shadow completion synchronization, and low-level PDMA queue diagnostics all integrate here. It is a key control plane when host software and ARC firmware cooperate around PDMA queue handling.

## Risks
The risks mirror the NIC ARC auxiliary block: reset or window misconfiguration can brick the ARC path, override misuse can break memory semantics, and queue-shadow/DCCM mismatches can desynchronize firmware and host state. Because the block spans both control and debug functions, accidental writes can be costly.

## Test/Build Signals
Build-time signal is only successful inclusion. Runtime signals would include deterministic halt/run transitions, sane shadow queue counters, readable SEI/REI/ECC state, and successful ARC-assisted PDMA queue operation after initialization.
