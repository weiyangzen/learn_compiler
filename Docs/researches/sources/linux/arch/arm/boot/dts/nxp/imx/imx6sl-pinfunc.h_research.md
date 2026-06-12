# Research: sources/linux/arch/arm/boot/dts/nxp/imx/imx6sl-pinfunc.h

## Purpose
This header provides the pin multiplexing definition table for the i.MX6 SoloLite family. Like the other i.MX pinfunc headers, it converts descriptive pad/function symbols into a five-cell tuple `<mux_reg conf_reg input_reg mux_mode input_val>`, allowing DTS files to express pad setup symbolically instead of embedding register offsets directly.

The file is expansive, with 1060 macro definitions across 1073 lines, and it reads as the authoritative pad map for the SoloLite pin controller. Compared with the i.MX6QDL table, this file shows a different peripheral mix, especially heavy coverage for e-paper display control and display-related blocks.

## Important APIs/Data Structures
The macro namespace `MX6SL_PAD_*__*` is the entire public surface. Each macro represents one pad bound to one alternate function, encoded as five numeric cells.

The tuple data structure is explicitly documented in-file:

- `mux_reg`: mux selection register offset.
- `conf_reg`: pad configuration register offset.
- `input_reg`: select-input register offset where required.
- `mux_mode`: alternate function number for the pad.
- `input_val`: daisy/input selector value.

The important structural trait is many-to-one pad expansion. Early lines show `AUD_*` pads multiplexed across audio, I2C, UART, FEC, ECSPI, SD, and GPIO roles. Later regions make the SoloLite specialization clearer through dense `EPDC_*` and `SPDC_*` alternatives, for example:

- `EPDC_DATAxx`
- `EPDC_PWR_*`
- `SPDC_DATAxx`
- `LCD_DATAxx`
- `CSI_DATAxx`

That mixture indicates this header is central for boards that repurpose the same pins between display, camera, storage, and serial functions.

## Control Flow
There is no executable control flow. Its lifecycle is compile-time data expansion:

1. A DTS/DTSI source includes the SoloLite pinfunc header.
2. Pinctrl groups reference `MX6SL_PAD_*__*` macros.
3. Preprocessing substitutes each macro with five cells.
4. The resulting device tree blob carries those cells to the Linux i.MX pinctrl subsystem.

The absence of helper logic means behavior is entirely determined by the table contents and by which macros downstream DTS authors choose.

## Dependencies
Direct dependencies are minimal:

- C preprocessor macro expansion.
- Header guard `__DTS_IMX6SL_PINFUNC_H`.
- A consumer expecting five cells in the documented order.

From file placement and Linux DTS conventions, the practical dependency is the NXP/Freescale i.MX device tree pinctrl binding model. This header itself is self-contained: it includes no other headers and contains no computed expressions.

## Integration Points
This file integrates with board descriptions for i.MX6SL systems, especially boards using the SoloLite display and peripheral set. The macro catalog exposes the pinmux choices that higher-level DTS nodes must reconcile.

Visible integration domains include:

- Display and e-paper: `EPDC`, `SPDC`, `LCD`.
- Imaging: `CSI`.
- Networking: `FEC`.
- Storage: `SD1`, `SD2`, `SD3`, `SD4`.
- Serial/control buses: `UART1-5`, `I2C1-3`, `ECSPI1-4`.
- Audio/clocking: `AUD3`, `AUD4`, `SPDIF`, `PWM`, `AUDIO_CLK_OUT`.
- GPIO and system control: watchdog, GPIO banks, USB OTG power/overcurrent pins.

The tail of the file ends on `UART1`, `WDOG_B`, and related control pins, reinforcing that the table is a full-coverage SoC mux description rather than a function-clustered subset.

## Risks
- Cross-SoC confusion: `MX6SL_*` definitions are SoloLite-specific and should not be treated as interchangeable with `MX6QDL_*` or `MX6SLL_*` tables even when peripheral names look similar.
- Dense display multiplexing risk: the EPDC/SPDC/LCD/CSI overlap means pin assignment errors can break multiple subsystems or block future board variants.
- Daisy-chain correctness risk: entries with non-zero `input_reg` and varying `input_val` depend on exact select-input programming, so substituting a “similar” macro is not safe.
- Manual maintenance risk: the file is large enough that a single incorrect numeric field could survive superficial review.
- Runtime-only failure risk: device tree preprocessing can succeed even when the chosen mux is electrically wrong for the board.

## Test/Build Signals
- Strong consistency signal: the file uses one repeated macro schema with no local exceptions.
- Scope signal: 1060 macro definitions make this the largest of the three researched headers, which suggests broad SoC coverage and likely generated provenance.
- Build signal: success is primarily validated by DTS preprocessing and subsequent device tree compilation; there is no unit-testable code in the header itself.
- Negative signal: no comments annotate individual pads, so there is little in-file guidance beyond the tuple contract and macro names.
- Closure signal: the header terminates cleanly with `#endif /* __DTS_IMX6SL_PINFUNC_H */`, indicating no optional sections or variant fragments within the file.
