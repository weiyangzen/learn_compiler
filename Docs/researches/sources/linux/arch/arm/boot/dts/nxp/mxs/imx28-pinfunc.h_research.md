# Research: sources/linux/arch/arm/boot/dts/nxp/mxs/imx28-pinfunc.h

## Purpose
This file provides the i.MX28-specific pin mux constant table used by DTS pinctrl nodes. It is the larger sibling of the i.MX23 header, covering the broader pad set on i.MX28.

## Important APIs/Data Structures
The important interface is the dense set of `MX28_PAD_*__*` macros, each representing one mux choice. It relies on `mxs-pinfunc.h` for shared drive-strength, voltage, and pull-up constants.

## Control Flow
The header itself has no execution path. Its values flow from preprocessor expansion into compiled DTBs, then into the MXS pinctrl driver when the kernel parses device tree.

## Dependencies
Dependencies are the MXS pinctrl binding format, the shared `mxs-pinfunc.h` header, and DTS files that use these symbols correctly. The final interpretation also depends on the actual register layout of the i.MX28 IOMUX hardware.

## Integration Points
Board DTS files in the MXS subtree include this header to describe NAND, LCD, SSP, UART, EMI, and GPIO multiplexing. It integrates directly with the `fsl,pinmux-ids` or equivalent MXS pinctrl properties used by those boards.

## Risks
This is effectively generated data with low semantic structure, so review errors are easy to miss. The main failure mode is semantically wrong but syntactically valid pad assignments that only show up as board bring-up issues.

## Test/Build Signals
Compilation of the consuming DTS files is the immediate build signal. Hardware boot and peripheral smoke tests on i.MX28 boards provide the real functional signal.
