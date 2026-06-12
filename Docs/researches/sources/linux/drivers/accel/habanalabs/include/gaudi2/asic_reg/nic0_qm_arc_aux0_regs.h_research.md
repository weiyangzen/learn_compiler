# Research: sources/linux/drivers/accel/habanalabs/include/gaudi2/asic_reg/nic0_qm_arc_aux0_regs.h

## Purpose
This header defines the auxiliary control block for the ARC microcontroller attached to `NIC0_QM`. It exposes reset, boot vector, memory-window, interrupt, ECC, queue-shadow, and bus-override registers that let host software manage the embedded ARC and its queue-management sideband state.

## Important APIs/Data Structures
The register families are substantial. Early registers such as `RUN_HALT_REQ`, `RUN_HALT_ACK`, `RST_VEC_ADDR`, and `ARC_RST*` control ARC lifecycle. Address window registers map SRAM, PCIe, CFG, and HBM regions. `GENERAL_PURPOSE_*`, `CONTEXT_ID_*`, and `CID_OFFSET_*` provide context tables. `SW_INTR_*`, `IRQ_INTR_MASK_*`, `ARC_SEI_*`, and `ARC_REI_*` form the interrupt surface. `DCCM_QUEUE_*` arrays describe internal queues with base, size, PI/CI, push, occupancy, and valid-entry state. `CBU_*` and `LBU_*` override groups tune AXI user/cache/protection behavior for coherent and local bus paths.

## Control Flow
The host-visible sequence is: halt or reset the ARC, program reset vector and memory windows, optionally configure context tables and queue storage in DCCM, set interrupt masks, then release the ARC to run. During operation, software can inject software interrupts, inspect SEI/REI state, poll ECC syndromes, and observe DCCM queue PI/CI or shadow completion state. The header itself has no code, but its layout strongly implies firmware-management workflows.

## Dependencies
This block complements `nic0_qm0_regs.h` by giving software a control plane into the queue manager's ARC. It also relies conceptually on the NIC memory map, HBM windows, and the surrounding Gaudi2 queue infrastructure available through sibling headers.

## Integration Points
Firmware boot and recovery paths, queue shadow synchronization, interrupt servicing, and low-level debug tooling integrate here. The `QMAN_CQ_*_SHADOW_CI` registers are especially relevant when host software must reconcile hardware completion state with ARC-managed queue state.

## Risks
This block has many knobs with system-wide blast radius. Bad reset-vector or memory-window programming can strand the ARC; misconfigured user/cache overrides can break ordering or coherency; queue shadow and DCCM queue programming errors can desynchronize firmware and host views; and ECC/error registers require disciplined handling to separate transient from fatal conditions.

## Test/Build Signals
Build-time validation is only that the macros exist and the header preprocesses. Useful runtime signals would include `RUN_HALT_ACK` matching requests, stable reset/boot behavior, plausible DCCM queue occupancy counters, and readable SEI/REI/ECC status during fault injection or recovery testing.
