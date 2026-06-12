# Research: sources/linux/arch/arm/boot/dts/xilinx/Makefile

## Purpose
This makefile lists Xilinx Zynq ARM DTBs. It is the supported board manifest for the 32-bit Zynq platform set in this tree.

## Important APIs/Data Structures
The file uses `dtb-$(CONFIG_ARCH_ZYNQ) += ...` with a flat set of board targets including ZC7xx, Zed, Zybo, MicroZed, and several derivative boards. The list is the operative data.

## Control Flow
When `CONFIG_ARCH_ZYNQ` is enabled, Kbuild appends every listed Zynq DTB target and compiles them. The file itself contains no special overlay or flag logic.

## Dependencies
It depends on the named DTS files and `CONFIG_ARCH_ZYNQ`. Shared Zynq `.dtsi` includes and FPGA-related peripheral descriptions are external dependencies.

## Integration Points
This makefile ties Xilinx Zynq boards into ARM DTB packaging and is the main inventory of supported upstream Zynq board descriptions under `arch/arm`.

## Risks
The platform list is broad enough that board-specific regressions may escape if CI only compiles a subset. As with most manifest files, forgetting to add a new DTS here would silently suppress its build output.

## Test/Build Signals
Successful compilation of the listed Zynq DTBs is the immediate signal. Representative hardware boot tests across at least reference and hobbyist boards provide stronger runtime coverage.
