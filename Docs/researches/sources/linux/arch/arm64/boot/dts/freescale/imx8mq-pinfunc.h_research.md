# Research: sources/linux/arch/arm64/boot/dts/freescale/imx8mq-pinfunc.h

## Purpose
This header defines symbolic pin multiplexing tuples for the i.MX8M Quad SoC. Device-tree sources include it so pinctrl groups can describe which physical pad should be connected to which hardware block without hard-coding raw register offsets and mux selector values.

## Important APIs/Data Structures
The core data structure is a dense set of `#define` macros following the pattern `MX8MQ_IOMUXC_<PAD>_<FUNCTION>`. Each macro expands to the documented 5-cell tuple:

- `mux_reg`
- `conf_reg`
- `input_reg`
- `mux_mode`
- `input_val`

Unlike `imx8mp-pinfunc.h`, this file does not define convenience electrical-setting macros at the top; it is focused on mux metadata only.

The table covers several categories of pads and functions:

- Always-on and boot-related pads such as PMIC standby/on requests, ONOFF, POR, RTC reset, and the boot/JTAG/test mode definitions at the end of the file.
- Peripheral muxes for GPIO, `USDHC1/2`, `ENET1`, USB OTG ID/power/overcurrent, UART1-4, SPI test triggers, PCIe clock request, QSPI, raw NAND, SDMA external events, PWM, and clock observation paths.
- Special-purpose observation/debug outputs (`OBSERVE_MUX_OUT*`, `CCMSRCGPCMIX_OBSERVE*`, `TPSMP_*`) that indicate the header is used for both functional routing and silicon debug visibility.

The final block with `MX8MQ_IOMUXC_TEST_MODE`, `BOOT_MODE0/1`, `JTAG_*`, and `RTC` is structurally different because those entries do not represent alternate functions in the same way as general-purpose pads, but they still fit the tuple consumer model.

## Control Flow
This file contributes declarative input to the Linux device-tree and pinctrl stack rather than imperative logic.

Operationally:

1. DTS files include the header and reference tuple macros in `fsl,pins` lists.
2. Device-tree compilation substitutes the macro values directly into the pinctrl property.
3. During boot, the i.MX pinctrl driver consumes each tuple and programs the mux register, pad config register, and optional daisy/input selector register in the order implied by the tuple layout.
4. Peripheral drivers then rely on those pad choices to access storage, Ethernet, serial, NAND, or debug routes correctly.

Because the tuple format is positional, the control-flow dependency is really a data-contract dependency between this header, DTS authors, and the pinctrl parser.

## Dependencies
The header depends on:

- The i.MX8MQ pinctrl device-tree binding using 5-cell pin descriptors.
- Linux board DTS/DTSI files that include the header by name.
- The i.MX pinctrl driver implementation that knows how to interpret tuple members and optional input daisy selectors.
- Register definitions sourced from the SoC hardware manual or generation pipeline that produced the table.

There are no function, type, or include dependencies beyond preprocessor use because the file is a standalone constants database.

## Integration Points
Typical integration points are board pinctrl nodes such as UART console groups, SD/MMC groups, RGMII Ethernet groups, NAND/QSPI storage routing, and USB control pins. The table also integrates with lower-level platform concerns:

- PMIC and power sequencing pins for early boot.
- Debug and manufacturing flows through JTAG, boot mode, observe outputs, and test-trigger functions.
- PCIe reference/clock request wiring and clock observation paths.

The naming convention is the main usability feature: board authors find a pad, choose one of its legal functions, and place the tuple into a DTS pin group.

## Risks
- This file is mostly generated register metadata, so correctness failures are subtle and hardware-specific rather than compile-time-visible.
- Because no pad-control helper constants are included here, DTS authors must source electrical settings elsewhere or write raw values; that increases the chance of inconsistent pad configuration across boards.
- Similar-looking function names can hide important differences, such as DCE vs DTE UART roles or multiple clock request lines for different controllers.
- Debug/test/observe functions live beside production functions, which creates room for accidental selection of a diagnostic path in a board file.
- The tail entries for boot and JTAG modes are sensitive because misuse can interfere with bring-up, recovery, or debug access.

## Test/Build Signals
- The immediate build signal is successful preprocessing and device-tree compilation when downstream DTS files reference these macros.
- There is no unit test surface in the header itself.
- Real validation comes from peripheral behavior on target hardware: UART console availability, SD/MMC detection, Ethernet traffic, NAND/QSPI boot behavior, USB ID/overcurrent sensing, and PCIe enumeration.
- Review of generated DTB contents or pinctrl debug output is valuable because many mistakes manifest only after the pinctrl driver applies the tuple data at runtime.
