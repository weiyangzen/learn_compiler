# Research: sources/linux/include/dt-bindings/pinctrl/pads-imx8qm.h

## Purpose

This header defines pad IDs and mux-function tuples for the NXP/Freescale i.MX8QM SoC. It gives device trees readable constants for a large pin set spanning SIM, M4/M41, GPT, UART, PMIC/SCU, LVDS, MIPI, HDMI, ESAI/SPDIF, SPI, Ethernet, PCIe, USB, storage, and GPIO-related pads.

## Important APIs/Data Structures

- `IMX8QM_<PAD>` constants assign numeric pad IDs.
- `IMX8QM_<PAD>_<DOMAIN>_<SIGNAL>` constants map a pad to a peripheral signal and mux mode, expanding as `<pad-id> <mux-mode>` cells.
- `COMP_CTL_GPIO_*_PAD` constants expose companion-control pads with a mux value of `0`.
- Mux modes vary by pad; examples include primary hardware functions, DMA UART alternatives, VPU TSI signals, LSIO GPIO mappings, and connectivity functions.
- `_IMX8QM_PADS_H` protects the binding declarations.

## Control Flow

There is no code path or function call graph. The header participates in DTS preprocessing. The expanded cells are read by the i.MX8QM pinctrl driver when it applies a selected pinctrl state.

## Dependencies

- No direct header includes.
- Depends on the i.MX8QM pinctrl binding and driver using the same pad ID and mux numbering.
- Depends on board DTS files adding compatible pad-control flags after the macro expansion where the binding requires them.

## Integration Points

- Used by i.MX8QM `.dtsi` and board `.dts` files.
- Bridges SoC reference manual pad names to Linux pinctrl configuration cells.
- Integrates with many subsystem drivers indirectly because their device nodes reference pinctrl states built from these macros.

## Risks

- This is a large table where a wrong mux number can select a valid but unintended peripheral, which may only fail at runtime.
- Pad IDs are positional ABI data for DTBs; renumbering or deleting constants can break existing boards.
- Several pads have similarly named alternate functions across DMA, LSIO, connectivity, and VPU domains, raising copy/paste risk.
- Companion-control pads affect electrical or voltage domains and can have board-wide consequences if configured incorrectly.

## Test/Build Signals

- i.MX8QM DTB compilation checks macro presence and cell syntax.
- Schema validation can catch malformed pinctrl properties but not every pad/function semantic mismatch.
- Runtime signals include successful probe and operation of affected peripherals, plus pinctrl debug output showing expected mux selections.
