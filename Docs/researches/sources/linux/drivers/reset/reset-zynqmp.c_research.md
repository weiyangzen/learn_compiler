# Research: sources/linux/drivers/reset/reset-zynqmp.c

## Purpose
Exposes Xilinx ZynqMP, Versal, and Versal Net firmware reset IDs through the reset-controller framework.

## Important APIs/Data Structures
`struct zynqmp_reset_soc_data` provides the firmware reset ID base and reset count. `struct zynqmp_reset_data` embeds `reset_controller_dev` and points at SoC data.

## Control Flow
Probe selects SoC data from the compatible string, configures one-cell OF translation, and registers the controller. Assert, deassert, pulse reset, and status call ZynqMP firmware APIs with `reset_id + id`. The driver registers at `arch_initcall`.

## Dependencies
Depends on Xilinx firmware calls from `linux/firmware/xlnx-zynqmp.h`, platform devices, OF matching, and reset-controller core.

## Integration Points
Compatible strings are `xlnx,zynqmp-reset`, `xlnx,versal-reset`, and `xlnx,versal-net-reset`. Consumers pass a firmware reset index as the single reset cell.

## Risks
All operations depend on firmware availability and reset ID numbering. The OF xlate returns the raw argument without range checking; the reset core must enforce valid IDs.

## Test/Build Signals
Build requires Xilinx firmware headers. Runtime signals include successful firmware reset assert/release/pulse and status calls across each supported SoC count.
