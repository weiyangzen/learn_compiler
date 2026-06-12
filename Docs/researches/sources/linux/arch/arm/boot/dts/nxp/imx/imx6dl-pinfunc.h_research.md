# Research: sources/linux/arch/arm/boot/dts/nxp/imx/imx6dl-pinfunc.h

## Purpose

This header enumerates pad mux options for the i.MX6 DualLite family under the `MX6QDL` naming convention used by shared i.MX6 Quad/DualLite device-tree content. It supplies symbolic macros that expand to the standard five-cell pin function tuple, allowing DTS pinctrl groups to express pad routing for camera, display, ECSPI, UART, I2C, SD, audio, trace, and GPIO functions without hardcoding raw register metadata inline.

## Important APIs/data structures

- The documented tuple format is the same five-cell record used by the other i.MX pinfunc headers: `<mux_reg conf_reg input_reg mux_mode input_val>`.
- The API surface is the set of `MX6QDL_PAD_<pad>__<function>` macros.
- Each macro represents one legal muxing of one pad and may include an input daisy selection when the function is receive-side or otherwise needs explicit routing.
- The namespace shows DualLite sharing with Quad through the `MX6QDL_` prefix, which is itself an important integration signal for common DTS fragments.
- The file contains 1,075 macro definitions across 1,088 lines, covering a large portion of the SoC pad matrix.

## Control flow

There is no executable control flow in the header. Its external usage path is:

1. Device-tree sources include the header and choose `MX6QDL_PAD_*__*` macros inside pinctrl state definitions.
2. The preprocessor expands each chosen macro to five cells.
3. The compiled device tree carries those cells to the kernel.
4. i.MX pinctrl/IOMUX setup code applies the encoded mux mode, pad register, and optional input select settings at boot or driver probe time.

The file itself is an ordered table, starting with camera/display-oriented pads such as `CSI0_*` and `DI0_*` and proceeding through broader SoC pad groups.

## Dependencies

- Depends on the device-tree build flow and preprocessor macro expansion.
- Depends on kernel-side pinctrl consumers expecting five-cell entries in this exact order.
- Depends on the i.MX6QDL register map and mux mode numbering that these constants encode.
- Uses only local header guards and comments, so it is standalone and designed for direct inclusion by DTS sources.

## Integration points

- Integrates with shared i.MX6 Quad/DualLite DTS/DTSI files through the `MX6QDL` macro namespace.
- Bridges board-level pinctrl declarations to IOMUX programming for display, camera, UART, ECSPI, I2C, SD card, audio, trace, EIM, and GPIO roles.
- Several pads expose two macros under the same mux mode for opposite signal directions with different input select semantics, such as UART TX/RX and RTS/CTS pairs; that is a critical integration detail for serial peripherals.
- The presence of ARM trace, LCD, CSI, and SDMA external event routes indicates the header is used by both production peripheral setups and low-level debug or instrumentation configurations.

## Risks

- Shared `MX6QDL` naming can encourage reuse across SoC variants, but any board assuming support beyond DualLite-compatible routing could select macros that are syntactically valid yet semantically wrong for its exact silicon context.
- Some entries reuse the same mux mode for paired functions and distinguish them via `input_reg` and `input_val`; choosing the wrong companion macro can leave a peripheral half-configured.
- Alternate debug and trace functions live beside standard peripheral mappings, so accidental selection can steal pins from camera/display or serial interfaces.
- The file is dense and table-driven, which minimizes code complexity but makes human review difficult; single-cell mistakes are hard to notice.
- There is no internal mechanism here to detect conflicting board pinctrl assignments or impossible combinations across subsystems.

## Test/build signals

- The file is structurally regular: license, guard, tuple-format comment, 1,075 macro definitions, and closing `#endif`.
- Successful DTS preprocessing/compilation is the immediate build signal for correctness at the syntax/interface level.
- The consistent naming and contiguous register-offset style suggest a systematic source, which improves confidence in coverage.
- No executable tests or validation annotations are embedded in the file, so functional confidence depends on downstream board builds and runtime pin behavior.
