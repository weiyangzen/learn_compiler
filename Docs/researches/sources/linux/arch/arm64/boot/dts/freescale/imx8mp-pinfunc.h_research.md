# Research: sources/linux/arch/arm64/boot/dts/freescale/imx8mp-pinfunc.h

## Purpose
This header defines the i.MX8M Plus pin multiplexing constants used by device-tree source files under the ARM64 Freescale/NXP platform support. It serves as the symbolic interface between board DTS pinctrl nodes and the SoC IOMUX controller driver by naming every supported pad-function combination and by exposing common pad-control bit masks for electrical settings.

## Important APIs/Data Structures
The file is entirely macro-based. Its two important macro families are:

- Pad-control helper macros such as `MX8MP_DSE_X1`, `MX8MP_FSEL_FAST`, `MX8MP_ODE_ENABLE`, `MX8MP_PULL_UP`, `MX8MP_HYS_SCHMITT`, `MX8MP_PULL_ENABLE`, and `MX8MP_SION`. These are bit fields composed into the pad configuration cell that DTS authors place after a mux macro in `fsl,pins` arrays.
- Function selection macros named in the pattern `MX8MP_IOMUXC_<PAD>__<FUNCTION>`. Each expands to a 5-cell tuple documented in the header as `<mux_reg conf_reg input_reg mux_mode input_val>`.

Two convenience composites stand out:

- `MX8MP_USDHC_DATA_DEFAULT` bundles fast slew, pull-up, Schmitt trigger, and pull enable for SD/eMMC data pins.
- `MX8MP_I2C_DEFAULT` adds pull-up, Schmitt trigger, pull enable, and `SION`, reflecting the common need to force the input path active for I2C lines.

Representative mapping groups in the table show the breadth of integration: GPIO banks, `USDHC1/2/3`, `ENET_QOS`, `ENET1`, `I2C4/5/6`, `UART1-4`, `PWM`, `CAN`, `SAI6/7`, PDM, HDMI DDC/CEC/HPD, PCIe clock request, SDMA events, and assorted clock outputs.

## Control Flow
There is no executable control flow in the C sense; this is declarative data for the device-tree toolchain.

The effective runtime flow is:

1. A board DTS or DTSI includes this header.
2. A pinctrl node emits `fsl,pins = <MX8MP_IOMUXC_... pad_ctrl_bits>;`.
3. The device-tree compiler preserves the five mux cells and the separate pad-config value in the flattened tree.
4. The i.MX pinctrl driver reads those cells during boot, programs the mux register at `mux_reg`, the pad config register at `conf_reg`, optionally programs the daisy/input register at `input_reg`, selects the alternate function `mux_mode`, and writes the input selector `input_val`.

The ordering encoded in each macro matters because Linux pinctrl bindings expect this exact tuple layout for the i.MX8MP family.

## Dependencies
Direct dependencies are limited to the device-tree preprocessor and the consumer DTS files that include the header. Conceptually it depends on:

- The i.MX pinctrl binding format for `fsl,pins`.
- The corresponding Linux pinctrl driver that interprets 5-cell tuples for i.MX8M-class SoCs.
- The underlying i.MX8MP reference manual or generator source that produced the register offsets and daisy-chain selectors.

The helper macros also depend on the pad-control register layout remaining aligned with the bit assignments documented near the top of the file.

## Integration Points
Primary integration happens in board-level DTS/DTSI pin groups for peripherals. Common patterns this header supports include:

- Storage routing via `USDHC*` pins, often paired with `MX8MP_USDHC_DATA_DEFAULT`.
- I2C routing where `MX8MP_I2C_DEFAULT` and `MX8MP_SION` are important for bidirectional open-drain signalling.
- Ethernet bring-up through `ENET_QOS_*` and `ENET1_*` selections.
- Audio/display pin assignment via `AUDIOMIX_*`, `PDM`, `SPDIF`, and HDMI-related pads.
- Low-level board controls such as watchdog, PMIC ready, boot/debug-related signals, and external clocks.

Because the macro names embed both pad and function, DTS authors use this file as the canonical lookup table when selecting alternate functions for a board design.

## Risks
- The file is effectively generated data, so a single wrong register offset or `input_val` silently misroutes hardware and is hard to debug from board symptoms alone.
- `MX8MP_SION` is powerful but easy to misuse; forcing input paths unnecessarily can increase power use or create confusing signal behavior, while omitting it on I2C-style lines can break reads.
- The helper bit macros are SoC-specific. Reusing pad-control values from another i.MX family can produce electrically invalid settings even when mux selections look similar.
- Several pads expose the same peripheral signal with different daisy values; choosing the wrong macro can select a valid mux mode but the wrong input source.
- Since the file mixes mux tuples and pad-control constants, consumers must keep the tuple cells and the final pad-config cell separated correctly in DTS arrays.

## Test/Build Signals
- Successful device-tree compilation is the first signal: syntax or macro-name errors in DTS consumers will fail `dtc` or kernel builds.
- This header itself has no standalone tests and is not compiled into object code.
- Practical validation comes from board bring-up signals: storage enumeration, I2C probe success, Ethernet link activity, UART console behavior, HDMI hotplug/DDC operation, and similar peripheral-specific boot logs.
- For regression checking, grepping DTS `fsl,pins` entries that include this header is useful because the header structure implies stable 5-cell tuples plus one pad-control cell.
