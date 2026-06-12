# Research: sources/linux/drivers/accel/habanalabs/include/gaudi2/asic_reg/pcie_vdec0_brdg_ctrl_regs.h

## Purpose
This header defines the primary register map for the PCIe video-decoder bridge control block. It exposes clock-gating control, idle masking, watchdogs, graceful stop, interrupt and AXI-violation reporting, protection policy, ARC message masking, and trace/statistics registers.

## Important APIs/Data Structures
Key offsets include `CGM_DISABLE`, `IDLE_MASK`, `APB_CGM_CNT`, `APB_ARB_WDOG_CNT`, `GRACEFUL`, `CAUSE_INTR`, `HBW_AXI_VIOL_CAUSE`, `LBW_AXI_VIOL_CAUSE`, sticky clear and mask registers, per-channel GIC interrupt masks, `DEC_*PROT` registers, `DEC_AXI_LEGAL_AXSIZE`, `ARC_MSG_MASK`, ARC start/finish LBW write-data registers, and trace selectors/addresses. Together they define the bridge's top-level state machine and fault-reporting surface.

## Control Flow
The practical control flow is: configure idle and clock-gating policy, establish watchdog and protection/legality settings, program interrupt masks, then run the bridge. At runtime, software polls or services `CAUSE_INTR` and violation registers, optionally requests a graceful stop, and uses trace or hardware-event registers for debugging.

## Dependencies
This register map depends on `pcie_vdec0_brdg_ctrl_masks.h` for field-level semantics and on the path-specific AXUSER headers for transaction attribute policy. It also sits adjacent to the decoder command and special-register headers in the Gaudi2 PCIe video-decoder subsystem.

## Integration Points
Bridge initialization, fault servicing, debug tracing, and shutdown/recovery code all integrate here. It is the authoritative control surface for the PCIe-to-video-decoder bridge itself, while adjacent headers specialize per-path metadata and scratch/security storage.

## Risks
The bridge is a chokepoint between PCIe and decoder traffic, so mistakes here can stall or misroute an entire subsystem. Protection, legality, and mask registers are particularly risky because they can either create faults or hide them. Graceful-stop logic also needs careful sequencing to avoid hanging active traffic.

## Test/Build Signals
Build signal is successful inclusion. Runtime signals include sensible interrupt-cause bits, expected AXI violation decoding when faults are induced, stable graceful-stop behavior, and meaningful trace outputs during bridge activity.
