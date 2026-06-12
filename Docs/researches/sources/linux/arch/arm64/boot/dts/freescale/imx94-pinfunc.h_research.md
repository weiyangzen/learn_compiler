# Research: sources/linux/arch/arm64/boot/dts/freescale/imx94-pinfunc.h

## Purpose

This header defines the i.MX94 pad muxing database for Linux devicetrees and also exposes named pad-control bitfields specific to the SoC. It serves two related purposes: symbolic selection of pad alternate functions via five-cell tuples, and symbolic construction of electrical configuration values through drive-strength, slew-rate, pull, open-drain, and hysteresis macros. Compared with the i.MX91 and i.MX93 pinfunc headers, it is broader and more feature-rich.

## Important APIs/data structures

- Pad-control configuration macros:
  - `IMX94_DSE_X1` through `IMX94_DSE_X6` define drive-strength encodings.
  - `IMX94_FSEL_FAST` and `IMX94_FSEL_SLOW` define slew-rate control.
  - `IMX94_PU_*`, `IMX94_PD_*`, `IMX94_OD_*`, and `IMX94_HYS_*` define pull-up, pull-down, open-drain, and Schmitt-trigger bits.
- Pinmux tuple contract:
  - The documented tuple is `<mux_reg conf_reg input_reg mux_mode input_val>`.
  - Every `IMX94_PAD_*__*` macro expands to that tuple and is meant for `fsl,pins` arrays.
- Namespace breadth:
  - The table covers conventional interfaces such as GPIO, LPUART, LPI2C, LPSPI, CAN, SAI, PDM, USDHC, and watchdog.
  - It also includes i.MX94-specific or less common integrations such as ECAT, XBAR1 crossbar signals, GPT_MUX_INOUT lines, I3C2, SINC3, FCCU, LPIT triggers, and external clock routing.
- The file spans 1,582 lines, indicating substantially larger pin coverage and alternate-function density than the i.MX91/i.MX93 headers.

## Control flow

The header is declarative, but its data feeds a standard runtime sequence:

1. A board DTS includes `imx94-pinfunc.h`.
2. Pinctrl groups choose `IMX94_PAD_*__*` symbols and combine them with electrical config bits, often OR-ing pad-control macros into the config cell supplied alongside the tuple.
3. The DT compiler emits the raw numeric cells.
4. The i.MX pinctrl driver programs mux registers, pad config registers, and optional daisy/input-select registers.

Within the file, there is a small amount of conceptual flow before the mux table begins: the electrical config bit definitions establish the vocabulary DTS authors use when composing pad settings. After that, the file proceeds as a large ordered mux table ending with PDM, SAI1, and watchdog entries.

## Dependencies

- Depends on Linux devicetree pinctrl bindings for i.MX/NXP SoCs.
- Depends on the i.MX94 pinctrl driver matching both the tuple layout and the pad-control bit meanings.
- Depends on board DTS files using the electrical config macros correctly when building pad config values.
- Depends on the SoC register map remaining aligned with the offsets encoded here.

## Integration points

- Directly integrated by i.MX94 board and SoC DTS/DTSI files.
- The pad-control macros integrate with `fsl,pins` configuration cells, making this header part of both routing and electrical tuning.
- Peripheral integration is broader than earlier SoCs because this table reaches into industrial and safety-related blocks like ECAT, FCCU, SINC, and crossbar routing.
- Shared pads connect multiple software subsystems: serial, audio, timers, networking/industrial interfaces, storage, and debug infrastructure all contend through this namespace.

## Risks

- This file combines mux selection and electrical tuning vocabulary, so mistakes can affect either logical routing or signal integrity.
- The unusually large scope raises maintenance risk: subtle errors in one industrial or safety-oriented alternate function may go untested on common boards.
- Input-select values are nontrivial and sometimes alternate between the same signal on different pads; wrong daisy values can yield receive-only failures that are hard to diagnose.
- Because i.MX94 adds many specialized functions absent from i.MX91/i.MX93, cross-SoC copy-paste of DTS pinctrl blocks is particularly unsafe.
- Board authors can accidentally create invalid pad configs by combining contradictory electrical bits, for example enabling pull-up and pull-down simultaneously, if the binding or driver does not sanitize them.

## Test/build signals

- The header has strong static integrity signals: clear include guards, explicit electrical config macros, tuple documentation, and a complete closing guard.
- The presence of both early and late table entries, plus a clean tail ending at watchdog definitions, suggests the generated table is complete.
- Build validation comes from successful preprocessing and `dtbs` generation for i.MX94 devicetrees that include both mux symbols and configuration macros.
- Runtime validation should include peripheral smoke tests across ordinary interfaces and i.MX94-specific blocks, plus inspection for pinctrl warnings or nonfunctional RX paths.
- Signal-integrity related issues may only surface under load or at speed, so basic probe success is weaker evidence here than for the simpler clock-ID header.
