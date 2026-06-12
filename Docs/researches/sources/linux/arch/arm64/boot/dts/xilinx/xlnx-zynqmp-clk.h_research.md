# Research: sources/linux/arch/arm64/boot/dts/xilinx/xlnx-zynqmp-clk.h

## Purpose
This header defines clock IDs for the ZynqMP firmware clock provider. DTS consumers use these constants to name firmware-managed clocks by function rather than by raw index.

## Important APIs/data structures
The file is effectively a flat numeric enum spanning PLLs, derived buses, peripheral clocks, mux internals, and watchdog or GEM references. Examples include top-level IDs like `IOPLL`, peripheral IDs like `UART0_REF`, and internal mux nodes like `VPLL_POST_SRC`.

## Control flow
There is no runtime logic. DTS files reference these IDs in clock phandles, and the firmware/clock driver uses the same numbering to resolve requests.

## Dependencies
The header depends on the ZynqMP firmware layer and clock driver preserving this ID numbering as a binding ABI.

## Integration points
It integrates with Xilinx ZynqMP DTS files, clock-controller bindings, and peripheral nodes that consume firmware clocks.

## Risks
Because the namespace mixes external consumer clocks with internal clock-tree nodes, accidental use of the wrong ID is possible. Renumbering would break existing DTS users even if the names stayed the same.

## Test/build signals
Build-time validation is only macro resolution. Runtime signals include clock lookup failures or misclocked peripherals if IDs are wrong.
