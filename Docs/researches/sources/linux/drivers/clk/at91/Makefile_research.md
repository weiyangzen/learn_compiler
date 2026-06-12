# Research: sources/linux/drivers/clk/at91/Makefile

## Purpose
Builds the AT91 PMC clock framework pieces and selects SoC-specific setup files based on AT91 family config symbols.

## Important APIs/Data Structures
- Core object lists: `pmc.o`, `sckc.o`, `clk-slow.o`, `clk-main.o`, `clk-pll.o`, `clk-plldiv.o`, `clk-master.o`, `clk-system.o`, `clk-peripheral.o`, `clk-programmable.o`.
- Optional feature objects keyed by `CONFIG_HAVE_AT91_*`.
- SoC setup selection for `at91rm9200.o`, `at91sam9260.o`, and related family files.

## Control Flow
Kbuild always compiles the common PMC/clock block sources for the AT91 subtree, then conditionally adds feature-specific helpers such as audio PLL, UTMI, USB, SMD, H32MX, generated clocks, and I2S muxes. Finally it includes SoC setup files according to machine-family symbols like `CONFIG_SOC_AT91RM9200` and `CONFIG_SOC_AT91SAM9`.

## Dependencies
- Consumes many AT91-specific config symbols from the arch/platform Kconfig layer.
- Depends on the top-level clk Makefile to recurse into the subtree only when `CONFIG_COMMON_CLK_AT91` is enabled.

## Integration Points
- The listed setup files in this work item (`at91rm9200.c`, `at91sam9260.c`) plug into this Makefile as SoC-specific entrypoints.
- The common objects implement the registration helpers those setup files call.

## Risks
- Repeated `obj-$(CONFIG_SOC_AT91SAM9)` lines accumulate multiple SoC setup files; changes here can subtly affect which compatibility hooks are built together.
- AT91 has many optional helper objects, so missing `CONFIG_HAVE_AT91_*` symbols can break SoC expectations at link time if setup code starts referencing absent helpers.

## Test/Build Signals
- Build signal is successful assembly of the PMC core plus the right SoC setup files.
- Runtime signals come from `CLK_OF_DECLARE` hooks in the setup files and successful registration of PMC clocks.
