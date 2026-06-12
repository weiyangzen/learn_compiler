# Research: sources/linux/drivers/clk/eswin/Makefile

## Purpose
This Makefile controls Kbuild output for the ESWIN clock subsystem, separating generic helper code from the SoC-specific EIC7700 provider.

## Important APIs/Data Structures
- `obj-$(CONFIG_COMMON_CLK_ESWIN) += clk.o` compiles the shared helper implementation.
- `obj-$(CONFIG_COMMON_CLK_EIC7700) += clk-eic7700.o` adds the EIC7700 topology/provider driver.

## Control Flow
- Kbuild includes `clk.o` whenever any ESWIN clock support selects the umbrella symbol.
- The SoC-specific driver is compiled only when the concrete EIC7700 option is enabled.

## Dependencies
- Depends on the ESWIN Kconfig symbols.
- Encodes the layering between reusable helper code (`clk.c`) and topology description (`clk-eic7700.c`).

## Integration Points
- Ensures that the generic registration routines are available whenever the SoC driver is built.
- Determines whether the module/platform driver for `eswin,eic7700-clock` reaches the final image.

## Risks
- If helper and SoC symbols fall out of sync, the SoC driver can lose its library support at link time.
- Mixed built-in/module combinations should be reviewed if the Kconfig model changes.

## Test/Build Signals
- Build validation is direct: link success depends on `clk-eic7700.o` finding exported helpers from `clk.o`.
- `COMPILE_TEST` plus the simple object split gives good structural build coverage.
