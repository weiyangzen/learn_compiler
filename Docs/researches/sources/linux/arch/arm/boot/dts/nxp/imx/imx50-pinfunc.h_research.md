# Research: sources/linux/arch/arm/boot/dts/nxp/imx/imx50-pinfunc.h

## Purpose
This header defines i.MX50 pad multiplexing constants for use in DTS files. It provides the symbolic-to-numeric mapping needed to configure the SoC's newer-generation multiplexed pads, including not only classic peripheral functions but also EPDC, ELCDIF, USB PHY, observe/debug, and storage-related routing options.

## Important APIs/Data Structures
Like the i.MX25 and i.MX35 headers, the file documents a five-cell tuple API:
`<mux_reg conf_reg input_reg mux_mode input_val>`

The macro table is large, with roughly 906 definitions in this header. The visible portion already shows broad subsystem coverage:
- keypad matrix pins (`KPP_*`)
- I2C, UART, CSPI/ECSPI
- GPIO fallbacks
- EIM/NANDF and WEIM data routes
- FEC signals
- USB and USB PHY status/data outputs
- timer, watchdog, PMIC, security/JTAG, and observe/trace routes

Example entries demonstrate how one pad can participate in several unrelated subsystems:
- `MX50_PAD_I2C3_SDA__I2C3_SDA`
- `MX50_PAD_I2C3_SDA__FEC_MDIO`
- `MX50_PAD_I2C3_SDA__USBOH1_USBOTG_PWR`

The `input_reg` and `input_val` fields are actively used for muxed UART, FEC, CSPI, and USB-related inputs in the visible subset.

## Control Flow
The control model is the standard DTS pinfunc flow:
1. A board DTS selects an `MX50_PAD_*__*` macro.
2. The macro expands into register offsets plus mux/input selection metadata.
3. Device-tree compilation carries those cells forward unchanged.
4. Platform pinctrl code later programs the corresponding mux and input-select registers.

The file pushes all routing choice to the DTS layer. Its contribution is completeness and precision: each legal alternate is named and parameterized.

## Dependencies
This header depends on DTS preprocessing and on an i.MX50-compatible consumer of the five-cell tuple layout. Because many definitions include nonzero input select metadata, correctness also depends on downstream code respecting `input_reg`/`input_val` rather than treating the tuple as mux-only information.

## Integration Points
This header is the pad-definition layer beneath i.MX50 board DTS builds, which the nearby Makefile narrows to `imx50-evk.dtb` and `imx50-kobo-aura.dtb` for the subset shown. The macro inventory also reveals its integration boundaries: it is where boards decide whether a pad belongs to display, Ethernet, storage, serial, USB, power-management, or debug wiring.

## Risks
The file's breadth creates multiplexing collision risk. A single pad may offer GPIO, communications, display, storage, and debug roles, so board DTS mistakes can produce valid but incompatible configurations. Another risk is that some alternates expose low-level debug, security, or PHY-status signals; those names suggest routes that should not be selected casually on production boards even though they are legal definitions.

## Test/Build Signals
Static signals are mostly structural:
- uniform five-cell macro definitions
- nonzero `input_reg`/`input_val` on muxed input paths such as UART and FEC variants
- successful DTS preprocessing and DT compilation for i.MX50 targets

Runtime signals matter more for this header than for a narrow GPIO-only table because it spans several high-contention subsystems. A DTB build proves the symbols are valid; real validation requires board-level checks that the selected alternates match the intended peripheral topology.
