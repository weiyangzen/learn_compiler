# Research: sources/linux/arch/arm/boot/dts/nxp/imx/imx6q-pinfunc.h

## Purpose
This header is a generated-style pin multiplexing catalog for the i.MX6Q/i.MX6DL device family. Its only job is to assign symbolic pad/function names such as `MX6QDL_PAD_SD2_DAT1__ECSPI5_SS0` to a five-cell numeric tuple documented in the file as `<mux_reg conf_reg input_reg mux_mode input_val>`. In practice, this gives device tree sources a stable macro vocabulary for describing `fsl,pins` entries without hardcoding raw register offsets inline.

The `MX6QDL_` prefix is significant: the table is shared across i.MX6 Quad and DualLite variants rather than being narrowly scoped to one exact chip name. The file is large, with 1031 macro definitions over 1044 lines, which signals that it is intended as the complete pad mux inventory for that SoC family rather than a hand-maintained subset.

## Important APIs/Data Structures
The effective API is the macro namespace itself. Each `#define` exports:

- A pad identifier and alternate function name encoded in the macro name.
- Five hexadecimal cells that map directly to IOMUX controller programming fields.

The tuple fields are the core data structure:

- `mux_reg`: offset of the mux control register for the pad.
- `conf_reg`: offset of the pad control register.
- `input_reg`: daisy-chain or select-input register offset, or `0x000` when unused.
- `mux_mode`: alternate-function selector value.
- `input_val`: daisy-chain selection value when an input path exists.

Naming carries semantic structure. Examples near the top of the file show one pad exposing several mutually exclusive roles:

- `MX6QDL_PAD_SD2_DAT1__SD2_DATA1`
- `MX6QDL_PAD_SD2_DAT1__ECSPI5_SS0`
- `MX6QDL_PAD_SD2_DAT1__EIM_CS2_B`
- `MX6QDL_PAD_SD2_DAT1__AUD4_TXFS`
- `MX6QDL_PAD_SD2_DAT1__KEY_COL7`
- `MX6QDL_PAD_SD2_DAT1__GPIO1_IO14`

That pattern repeats throughout the header and is the main abstraction consumers rely on.

## Control Flow
There is no runtime control flow in this file. The only flow is compile-time expansion:

1. A DTS or DTSI file includes the SoC pinfunc header.
2. A board pinctrl node references one of these macros in a pin list.
3. The C preprocessor expands the symbolic macro into the five numeric cells.
4. Device tree compilation preserves those cells for the i.MX pinctrl driver to interpret later.

Because the file is declarative, correctness depends on exact data fidelity rather than algorithmic behavior.

## Dependencies
This header has minimal direct dependencies:

- Standard preprocessor support for macro expansion.
- The header guard `__DTS_IMX6Q_PINFUNC_H`.
- DTS consumers that expect the five-cell tuple format documented in the comment.

Inferred from its location and naming, its practical dependency is the broader i.MX device-tree pinctrl convention in Linux, where `fsl,pins` arrays consume these tuples. The header itself includes no other files and defines no helper macros beyond the table.

## Integration Points
The main integration points are board-level and SoC-level device tree sources under the same Linux DTS hierarchy. This file bridges human-readable peripheral intent and register-oriented pinctrl configuration.

The peripheral coverage is broad and reveals where integration pressure exists:

- Storage and boot media: `SD1`, `SD2`, `SD3`, `SD4`, boot config pads.
- Networking and high-speed I/O: `RGMII`, `ENET_REF_CLK`, `USB_OTG`, `USB_H1/H2/H3`.
- Serial and control buses: `UART1-5`, `I2C1-3`, `ECSPI1-5`.
- Multimedia/display blocks: `IPU1`, `IPU2`, `CSI`, `HDMI`, `SPDIF`, `AUD4`, `AUD5`.
- Miscellaneous SoC functions: `GPIO`, `EPIT`, `GPT`, watchdog, key matrix, HSI.

The presence of both `IPU1` and `IPU2` alternatives is a useful SoC-family signal: this header serves a more display/video-heavy part than the SoloLite/SLL variants.

## Risks
- Wrong-header risk: a DTS using `MX6QDL_*` macros on a non-Q/DL SoC can compile if names exist locally but still encode the wrong mux layout for the target silicon.
- Silent tuple misuse: many entries use `0x000` for `input_reg`, so consumers must know which muxes actually require daisy selection and which do not.
- Function collision risk: each pad fans out to multiple incompatible roles, so board authors can easily create electrical or logical conflicts if they choose overlapping functions across subsystems.
- Variant ambiguity: the shared `MX6QDL` namespace simplifies reuse but can hide Quad-vs-DualLite assumptions if downstream code treats the table as universally valid.
- Review difficulty: the file is large and table-driven, so accidental numeric drift is hard to notice by visual review alone.

## Test/Build Signals
- Strong structural signal: SPDX header, guard macro, and consistent five-cell comment indicate this is intended for automated consumption.
- Scale signal: 1031 macro definitions suggest a generated or reference-derived source, which reduces stylistic variance but increases the cost of manual edits.
- Build-time signal: the meaningful validation path is device tree compilation and successful pinctrl consumption; the file has no standalone executable tests.
- Failure mode signal: integration mistakes will typically surface as undefined macro errors during DTS preprocessing or as misconfigured pads at runtime rather than as C compilation failures.
- End-of-file signal: the header closes cleanly with `#endif /* __DTS_IMX6Q_PINFUNC_H */`, with no trailing helper logic or conditional sections.
