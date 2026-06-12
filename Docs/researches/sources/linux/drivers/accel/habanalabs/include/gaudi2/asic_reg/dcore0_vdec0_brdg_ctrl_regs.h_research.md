# Research: sources/linux/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_vdec0_brdg_ctrl_regs.h

## Purpose
Defines the main VDEC0 bridge-control register block. The map includes clock-gating and idle control, watchdogs, graceful-stop handling, interrupt causes and masks, AXI violation detection, decoder protocol attributes, trace hooks, free-run counters, and captured fault addresses.

## Important APIs/Data Structures
The API is the `mmDCORE0_VDEC0_BRDG_CTRL_*` namespace. Important clusters are the front-end control and status registers, the interrupt and violation-reporting group, the decoder AXI protocol configuration registers, and the terminal last-address capture registers. The header exports 111 address macros over the range `0x41E3100`-`0x41E3734`; representative entries are `mmDCORE0_VDEC0_BRDG_CTRL_CGM_DISABLE`, `mmDCORE0_VDEC0_BRDG_CTRL_IDLE_MASK`, `mmDCORE0_VDEC0_BRDG_CTRL_APB_CGM_CNT`, `mmDCORE0_VDEC0_BRDG_CTRL_APB_ARB_WDOG_CNT`, `mmDCORE0_VDEC0_BRDG_CTRL_GRACEFUL`, `mmDCORE0_VDEC0_BRDG_CTRL_IDLE_CGM_CNT`.

## Control Flow
Expected use is to configure idle or clock behavior and decoder AXI attributes, enable or mask interrupts, run the decoder subsystem, and then inspect violation, trace, or last-address registers when bridge faults occur.

## Dependencies
Depends on `dcore0_vdec0_brdg_ctrl_masks.h` for field definitions and on bridge-control MMIO code. It also sits alongside per-client AXUSER banks that provide related transaction metadata.

## Integration Points
Integrates with VDEC bring-up, interrupt routing, protocol enforcement, and bridge fault handling.

## Risks
Bridge-control registers influence both system behavior and observability, so masking the wrong interrupt or clearing sticky terms too early can erase useful evidence. AXI protocol fields also carry compatibility risk with downstream interconnect expectations.

## Test/Build Signals
Build signal is simple inclusion. Runtime signals include sane interrupt or violation reporting and meaningful captured addresses after representative fault scenarios.
