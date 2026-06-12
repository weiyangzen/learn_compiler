# Research: sources/linux/drivers/accel/habanalabs/include/gaudi2/asic_reg/pcie_vdec0_brdg_ctrl_masks.h

## Purpose
This header supplies the bitfield definitions for the `PCIE_VDEC0_BRDG_CTRL` register block. It captures how software enables clock gating, masks idle conditions, requests graceful stop, interprets interrupt and AXI-violation causes, programs protection attributes, and manages per-channel statistics and wait counters.

## Important APIs/Data Structures
Important mask groups include `CGM_DISABLE`, `IDLE_MASK`, `GRACEFUL`, `CAUSE_INTR`, `HBW_AXI_VIOL_CAUSE`, `LBW_AXI_VIOL_CAUSE`, `AXI_VIOL_CLR_STICKY_TERM`, global and per-GIC interrupt masks, `DEC_*_{AWPROT,ARPROT}`, `DEC_AXI_LEGAL_AXSIZE`, `ARC_MSG_MASK`, hardware-event trace selectors, and later VCD/L2C/NRM/ABNRM interrupt-flow mask and wait-counter fields. The macros turn the bridge register file into a typed control/status schema.

## Control Flow
No code executes here, but the masks define the programming model. Software composes values for the bridge control registers, enables or masks interrupt sources, applies legal AXI size/protection rules, optionally initiates graceful stop, and later decodes sticky cause registers and statistical counters using these masks.

## Dependencies
These masks are paired with the addresses in `pcie_vdec0_brdg_ctrl_regs.h`. Several fields also correspond conceptually to the path-specific AXUSER headers, since interrupt and flow-control bits refer to the same `VCD`, `L2C`, `NRM`, `ABNRM`, and `DEC` channels.

## Integration Points
Any bridge driver code that writes control bits or interprets bridge fault/status registers should use this header. Without it, the raw register offsets are hard to use safely because many registers encode multiple unrelated status and policy fields.

## Risks
This file documents an error-prone block. Misusing masks can accidentally clear sticky faults, hide interrupt sources, or relax AXI legality checks that were supposed to protect the bridge. Because the interrupt cause field mixes fault and normal-event bits, ad hoc decoding would be especially fragile.

## Test/Build Signals
Compile-time signal is just consistency of macro names and preprocessing. Runtime validation would come from correct decoding of bridge interrupts and violations, successful graceful-stop sequencing, and meaningful statistics when paired with live bridge traffic.
