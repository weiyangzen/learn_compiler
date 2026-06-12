# Research: sources/linux/arch/arm/boot/dts/nxp/imx/imx25-pinfunc.h

## Purpose
This header defines the i.MX25 pin-function database used by DTS sources to configure pad multiplexing. It translates symbolic pad/function names into register-oriented tuples that carry enough information for mux selection, pad control, and daisy-chain input selection.

## Important APIs/Data Structures
The file documents a five-cell tuple format:
`<mux_reg conf_reg input_reg mux_mode input_val>`

That is a more explicit API than the packed i.MX1/i.MX27 scheme. Each macro exposes:
- the mux register offset
- the pad control register offset
- the input select register offset when relevant
- the mux mode
- the daisy/input selection value

Examples show how one physical pad fans out into several functions:
- `MX25_PAD_A17__A17`
- `MX25_PAD_A17__GPIO_2_3`
- `MX25_PAD_A17__SIM1_TX`
- `MX25_PAD_A17__FEC_TX_ERR`

This header is also notable for embedded behavioral comments around specific macros. The `MX25_PAD_SD1_CMD__ESDHC1_CMD` definition uses `0x10` in the mux-mode field and the file explains that removing the SION bit breaks SD card detect behavior. Similar `SION must be set` comments appear on `ESDHC2_CMD`-related definitions.

## Control Flow
The file is declarative, but the configuration flow implied by the tuple layout is:
1. DTS chooses a symbolic `MX25_PAD_*__*` macro.
2. Preprocessing expands the macro into five numeric cells.
3. The DT consumer later programs mux, pad-control, and optional input-select registers based on those cells.
4. Special cases such as ESDHC command pins rely on comments and encoded mode values to preserve silicon-specific behavior.

Unlike the simpler two-cell headers, this one carries enough structure for downstream code to distinguish output muxing from input daisy routing without decoding a packed bitfield.

## Dependencies
This header depends on a consumer that interprets the five-field tuple contract exactly as documented. It also depends on DTS sources using the symbolic names rather than re-encoding register offsets manually. The file has no local includes, so the important dependency is semantic: the DTS/pinctrl consumer must honor `input_reg` and `input_val`, and must preserve SION-bearing modes where documented.

## Integration Points
The macro names show integration with many i.MX25 subsystems, including GPIO, SIM, FEC, LCDC, CSPI, UART, USB, ESDHC, keypad, CSI, and AUDMUX-related signals. In practice this header is the pad-definition layer beneath i.MX25 board DTS files. It also lines up with the `CONFIG_SOC_IMX25` DTB targets declared in the sibling Makefile, which are the build outputs most likely to include these macros.

## Risks
This file carries an explicit hardware risk: the documented SD/ESDHC command-pin silicon behavior requires SION to remain set on certain macros. Replacing those symbolic definitions with superficially similar alternatives or hand-edited values could break card detection or other bidirectional use cases. A second risk is that the five-cell tuples are easy to copy incorrectly across pads, especially when multiple alternate functions differ only in `input_reg` or `input_val`.

## Test/Build Signals
Build-time signals are strong at the syntax level because malformed tuples will typically break DTS compilation. The file also contains domain-specific review signals:
- presence of nonzero `input_reg` and `input_val` on routed input paths
- preserved SION-bearing mux modes on the documented ESDHC command macros
- consistent tuple width across all macro definitions

Runtime validation is still necessary for contested pads, especially SD and Ethernet-related alternate functions, because successful compilation does not verify that the selected input path matches the board wiring.
