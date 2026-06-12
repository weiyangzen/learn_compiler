# Research: sources/linux/arch/arm/boot/dts/nxp/imx/imx7ulp-pinfunc.h

## Purpose
This header defines symbolic pin multiplexing constants for the i.MX7ULP device-tree layer. It exists so DTS authors can describe pad routing in terms of named pad/function combinations instead of embedding raw register offsets and mux values directly in board files. Compared with other i.MX pinfunc headers, this one describes the i.MX7ULP-specific pin controller encoding.

## Important APIs/data structures
The file exposes a flat macro API named `IMX7ULP_PAD_*__*`. Each macro expands to the 4-cell tuple documented in the header:

`<mux_conf_reg input_reg mux_mode input_val>`

That tuple shape is the key data structure and differs from the 5-cell format used by some other i.MX families. Observations from the file:

- `mux_conf_reg` combines the role served by separate mux/config offsets in other SoCs.
- `input_reg` is `0x0000` when no input select is needed, otherwise it points at a daisy/input select register.
- `mux_mode` is the alternate-function selector.
- `input_val` chooses the daisy option for shared input signals.

The macro namespace is organized by port banks such as `PTC`, `PTD`, `PTE`, and `PTF`, and exposes alternate functions spanning:

- `LPUART`, `LPI2C`, and `LPSPI`
- `TPM` timer channels
- `FXIO`
- `FB_*` external bus functions
- `SDHC`, `USB`, `TRACE`, `VIU`, and basic GPIO-style port functions

## Control flow
There is no executable logic in the header. Its effective use path is:

1. A DTS pinctrl block picks an `IMX7ULP_PAD_*__*` macro for each pad assignment.
2. Preprocessing expands the macro into a 4-cell numeric tuple.
3. The DTB carries those cells to the i.MX7ULP pinctrl driver.
4. The pinctrl driver programs the mux/config register and any needed input-select register.

Within the file, the “flow” is structural: every pad is listed repeatedly with alternate suffixes so one physical ball can be routed to different peripherals. The repeated input selectors with varying `input_val` values indicate that the same peripheral signal can often arrive from several pad candidates.

## Dependencies
Visible dependencies are limited and data-oriented:

- C preprocessor support and include guards.
- DTS consumers that know this header uses a 4-cell tuple rather than a 5-cell tuple.
- The corresponding i.MX7ULP pinctrl binding and driver implementation, which must interpret the positional cells consistently.

The file has no direct includes, helper macros, functions, or type definitions.

## Integration points
This header integrates with board-level DTS/DTSI pinctrl declarations for i.MX7ULP systems. Its contents are intended to feed pin selections for:

- Serial buses and console routing through `LPUART`
- I2C and SPI peripheral hookups through `LPI2C` and `LPSPI`
- Storage and boot-media wiring through `SDHC`
- Timer/capture/PWM-style routing through `TPM`
- USB, trace, video input, and external bus interfaces

Because the same logical signal often appears on multiple ports with different `input_val` encodings, board integration depends on selecting a macro that matches both the desired pad and the expected daisy-chain route.

## Risks
The file’s main risks come from its compact, positional encoding:

- Confusing this header’s 4-cell tuple with the 5-cell i.MX convention would break consumers.
- Many functions share identical suffixes across different ports, so visual similarity can hide wrong-pad selections.
- `input_reg` and `input_val` matter for receive paths; choosing a correct mux mode with the wrong daisy setting can still leave the peripheral nonfunctional.
- Some macros use high alternate modes such as `0xa`, `0xb`, or `0xc`, so code that assumes a narrow mux-mode range would be fragile.
- As a dense table of generated constants, it offers no local validation against duplicate or inconsistent definitions.

## Test/build signals
The file contains no executable tests and no compile-time sanity checks beyond normal preprocessing. The observable build/test signals are indirect:

- DTS builds succeed when the macro names and tuple width match the expected binding.
- Board DTBs configure the intended peripherals without pin conflicts.
- Runtime validation on hardware confirms both mux selection and daisy-input routing, especially for UART RX/CTS, I2C, SPI input lines, USB ID, and timer capture signals.
