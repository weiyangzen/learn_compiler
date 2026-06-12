# Research: sources/linux/arch/arm64/boot/dts/freescale/imx95-pinfunc.h

## Purpose
This header defines the pin multiplexing binding constants for i.MX95 pads. It lets device-tree pinctrl nodes specify a pad plus selected alternate function using a five-cell tuple understood by the i.MX pin controller binding.

## Important APIs/data structures
The file exports 726 `#define` macros across 865 lines. Each macro name follows the pattern:

- `IMX95_PAD_<pad_name>__<function_name>`

Each macro expands to a tuple documented in the file header:

- `<mux_reg conf_reg input_reg mux_mode input_val>`

Key data characteristics visible in the file:

- Each physical pad has multiple alternate functions, including GPIO, serial buses, timer channels, debug/JTAG, audio, storage, networking, and SoC-local mix block signals.
- Register offsets progress across the file from early debug pads to later AON/SAI/WDOG pads.
- Some alternates specify a real `input_reg`, while pure outputs or non-daisy-routed options use `0x0000`.
- `input_val` disambiguates daisy chain selection when several pads can feed the same peripheral input.

## Control flow
There is no executable logic. The effective control flow is declarative:

1. A DTS pinctrl node includes this header.
2. The DTS references one or more `IMX95_PAD_*` macros in `fsl,pins` style properties.
3. During preprocessing each macro becomes the five numeric cells.
4. The pinctrl driver later interprets those cells to program mux, pad config, and input select registers.

Within the file, entries are grouped by pad, not by peripheral, so consumers select from a per-pad decision table.

## Dependencies
- No includes in this header.
- Depends on the i.MX pinctrl binding format that expects five cells per pin-function entry.
- Depends on DTS files and the runtime pinctrl driver sharing the same tuple semantics.

## Integration points
- Board DTS and SoC DTSI pinctrl groups for UART, I2C, SPI, SAI, CAN, USDHC, JTAG, GPIO, and other peripherals.
- NXP i.MX pinctrl driver code that writes mux/config/input registers based on the tuple fields.
- Peripheral bring-up paths where pin routing and daisy selection must match board wiring.

The file clearly spans multiple mix domains, including wakeup, AON, camera, display, HSIO, and NETC-adjacent signals, so it is a central integration hub for board configuration.

## Risks
- Wrong tuple values compile successfully but can break pin routing in ways that look like peripheral driver bugs.
- Because entries are flat macros rather than structured tables, copy/paste edits risk mismatched register offsets or `input_val` settings.
- The file is large enough that manual review is difficult; local consistency is mostly implied by naming and ordering.
- `0x0000` as a placeholder for absent input selection must be interpreted correctly by downstream tooling and drivers.

## Test/build signals
- The header is syntactically simple and preprocesses cleanly if referenced correctly.
- Successful DT compilation is only a shallow signal; it does not prove tuple correctness.
- Stronger validation comes from runtime pin behavior on hardware, especially for peripherals with daisy-chain input selection.
- The end of the file closes cleanly with `#endif`, and the pad coverage runs through late SAI1 and watchdog-related pads, suggesting a complete generated binding slice rather than a partial hand-written fragment.
