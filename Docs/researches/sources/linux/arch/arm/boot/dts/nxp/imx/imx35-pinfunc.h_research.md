# Research: sources/linux/arch/arm/boot/dts/nxp/imx/imx35-pinfunc.h

## Purpose
This header is the i.MX35 pad-function catalog for device-tree sources. It maps symbolic pad/function names onto explicit register-selection tuples so DTS authors can describe board pinmuxing without embedding raw register constants inline.

## Important APIs/Data Structures
The documented tuple format is:
`<mux_reg conf_reg input_reg mux_mode input_val>`

That makes the header a large declarative table of register metadata. In the visible subset, the file covers nearly a thousand macro definitions and exposes several categories of pads:
- dedicated boot/reset/clock pads
- EMI/DRAM/NAND interface pads
- GPIO-capable pads
- multifunction pads for GPT, CSPI, EPIT, USB, IPU, I2C, AUDMUX, CAN, and trace/debug signals

Representative entries show the pattern clearly:
- `MX35_PAD_CAPTURE__GPT_CAPIN1`
- `MX35_PAD_CAPTURE__CSPI2_SS1`
- `MX35_PAD_CAPTURE__GPIO1_4`

The presence of nonzero `input_reg` values on many alternate functions shows that the table also encodes daisy-chain input selection, not just mux mode.

## Control Flow
The control flow is purely data-driven:
1. DTS picks a symbolic macro for a pad's desired role.
2. Preprocessing expands that macro into five numeric cells.
3. The DT consumer later programs the mux register, pad config register, and any needed input-select register.
4. Hardware boot/runtime behavior follows from the selected tuple.

Because the file includes both dedicated-function pads and GPIO-capable alternates, control decisions happen at DTS authoring time rather than in this header. The header's job is to enumerate the legal choices with precise register metadata.

## Dependencies
This file depends on the standard i.MX five-cell pinfunc contract being honored by DTS consumers. It also depends on downstream pinctrl code understanding when `input_reg` is meaningful and when it is zero. The header itself is self-contained apart from include guards.

## Integration Points
The path and naming make this header a direct integration point for i.MX35 board DTS files. The macro set shows tight coupling to:
- memory and external bus routing through the EMI/DRAM/NAND pads
- multimedia and display routing through IPU/CSI-related pads
- peripheral routing for serial, SPI, I2C, audio, USB, and CAN blocks

It also aligns with the `CONFIG_SOC_IMX35` DTB targets in the neighboring Makefile, which are the likely build products that depend on these definitions.

## Risks
The largest risk in this file is register-level complexity. Many pads have several alternates plus optional input select values, so a small mistake in `mux_mode` or `input_val` can produce a configuration that compiles cleanly but drives or samples the wrong signal. A second risk is mixed pad classes: some entries represent effectively fixed-function memory-interface pins while others are freely multiplexed GPIO/peripheral pads, and treating those categories as equally swappable in board code could create invalid configurations.

## Test/Build Signals
The header's main build signal is that DTS compilation succeeds when consumers reference these macros. Additional static review signals include:
- five-field consistency across definitions
- plausible nonzero `input_reg` values for alternate input-capable functions
- repeated GPIO alternates using mode `0x5` in many entries, which is a recognizable consistency pattern

Meaningful validation still requires DTB build coverage for i.MX35 boards and hardware-level confirmation for pads tied to memory, display, USB, or trace/debug functions.
