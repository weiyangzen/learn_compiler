# Research: sources/linux/arch/arm64/boot/dts/freescale/imx91-pinfunc.h

## Purpose

This header defines the i.MX91 pad multiplexing constants consumed by ARM64 device tree sources under the Freescale/NXP DTS hierarchy. It is a declarative pin database: every macro names one pad-to-function routing option and expands to the five-cell tuple expected by the i.MX pinctrl bindings. The file is not executable code; its role is to let board DTS files describe pad muxing and daisy-chain selection without repeating register offsets manually.

## Important APIs/data structures

- The core data structure is the documented tuple `<mux_reg conf_reg input_reg mux_mode input_val>`.
- Each `MX91_PAD_*__*` macro is effectively an API surface for DTS authors. Example families include debug pads (`DAP_*`), GPIO banks, UART, SPI, I2C, CAN, SAI, PDM, media, watchdog, and clock-related alternate functions.
- The naming pattern encodes both the physical pad and one alternate function, so a DTS can select a function by referencing a single symbolic macro in `fsl,pins` arrays.
- `mux_reg` and `conf_reg` are register offsets into the SoC IOMUX controller address space.
- `input_reg` identifies an optional input select register for signals that need daisy selection; zero means no separate input-select programming.
- `mux_mode` is the alternate-function selector written into the mux register.
- `input_val` is the daisy value written to `input_reg` when that register is present.

## Control flow

There is no runtime control flow in the header itself. The effective control flow occurs when downstream DTS files include this header and populate pinctrl groups:

1. A board DTS chooses one or more `MX91_PAD_*__*` macros in a `fsl,pins` property.
2. The devicetree compiler preserves the five-cell tuples in the generated DTB.
3. The Linux i.MX pinctrl driver parses each tuple during boot or device probe.
4. The driver programs mux, pad configuration, and optional input select registers in the order implied by the tuple fields.

Within the file, the only structural flow is ordered enumeration of pads from JTAG/debug pads through GPIO/media/peripheral pads and ending with audio/PDM/watchdog-related pads. The file size, 770 lines, indicates broad SoC coverage rather than a minimal board subset.

## Dependencies

- Depends on the i.MX DTS pinctrl binding convention that interprets each macro expansion as five integer cells.
- Depends on DTS/DTSI files including the header with C preprocessor support enabled in the kernel devicetree build.
- Depends on the Linux i.MX pinctrl driver and matching SoC IOMUX register map using offsets consistent with this header.
- Closely related to SoC reference manuals or generated pinmux tables, because the offsets and mux modes appear machine-generated from hardware descriptions.

## Integration points

- Board-level DTS and DTSI files are the direct integration point; they reference these macros inside `pinctrl-*` nodes.
- Peripheral nodes such as `lpuart`, `lpspi`, `lpi2c`, `can`, `sai`, `pdm`, `usdhc`, and media/display blocks depend on correct selection from this table.
- The header integrates implicitly with pin configuration values supplied alongside the mux tuple in `fsl,pins`; the tuple handles routing, while separate config bits determine bias, drive, and similar electrical settings.
- Shared signal groups show cross-subsystem integration: media/display alternatives on early GPIOs, audio/PDM alternatives near the end, and debug/JTAG reuse on DAP pads.

## Risks

- Because the file is a large generated constant table, the main risk is silent misrouting from an incorrect register offset, mux mode, or input daisy value.
- Zero `input_reg` fields can mask whether a signal truly lacks daisy selection or whether a table entry is incomplete.
- Multiple pads expose the same peripheral function with different `input_val` settings; choosing the wrong macro in a board DTS can create subtle RX/input failures while TX/output still appears correct.
- The i.MX91 table is clearly similar to the i.MX93 variant but not identical in register addresses and some input registers; copying pin selections across SoCs without revalidation is risky.
- Since the file contains no semantic grouping beyond names, manual edits are error-prone and could break only a narrow pad/function combination that normal smoke testing misses.

## Test/build signals

- Strong build signal: the header has normal include guards, SPDX metadata, and a valid macro-only format expected by DTS preprocessing.
- The tail of the file ends cleanly with `MX91_PAD_WDOG_ANY__*` definitions and the closing guard, suggesting the generated table is complete rather than truncated.
- Useful validation signals are successful `dtbs` builds for i.MX91 boards and absence of pinctrl warnings at boot.
- Runtime confidence comes from peripheral bring-up on boards that exercise representative functions from different pad banks, especially interfaces with input daisy selection such as UART RX, CAN RX, I2C, and SAI/PDM signals.
- There are no self-tests embedded in the header; regressions would surface only through DT compilation or hardware behavior.
