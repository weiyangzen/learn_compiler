# Research: sources/linux/arch/arm64/boot/dts/freescale/imx8mn-pinfunc.h

## Purpose
This header defines the i.MX8MN pinmux tuple catalog used by device-tree pinctrl descriptions. Compared with the i.MX8MM header, it focuses on the large set of mux tuples and omits the front-loaded pad-control convenience macro block.

## Important APIs/Data Structures
The core API is the extensive set of `MX8MN_IOMUXC_*` macros. The file explicitly documents each macro as a tuple of `<mux_reg conf_reg input_reg mux_mode input_val>`, which is the binding-level data structure expected by NXP pinctrl properties. The macros cover boot pins, GPIOs, Ethernet, storage, I2C, UART, audio, PDM, and many other alternate functions.

## Control Flow
DTS sources include the header, choose tuple macros for each pad assignment, and place the expanded tuples into pinctrl properties. DTC preserves the tuple cells in the DTB, and the i.MX8MN pinctrl driver later interprets them to program mux and input routing hardware.

## Dependencies
It depends on the i.MX8MN IOMUXC register layout and on DTS consumers using the tuple format expected by the NXP pinctrl binding. Because the Freescale Makefile builds several i.MX8MN boards and overlay-derived variants, this header is indirectly shared by many board descriptions.

## Integration Points
The header integrates with i.MX8MN base boards and overlays alike, especially where one board variant swaps Ethernet, UART, display, or storage functions onto the same pads. It also interfaces with DTC preprocessing in the same way as the broader NXP pinctrl header family.

## Risks
Large mux catalogs invite subtle copy/paste errors because many nearby entries differ only in one mode or daisy-chain selection. Since the tuple format is purely numeric after preprocessing, review and debugging are both harder once a wrong macro is chosen in DTS.

## Test/Build Signals
Build success for i.MX8MN DTBs proves the header is reachable and syntactically valid. Stronger confidence comes from exercising pinmux-sensitive peripherals on i.MX8MN boards and ensuring overlay-derived variants still select the intended alternate functions.
