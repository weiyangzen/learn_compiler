# Research: sources/linux/drivers/clk/imx/Makefile

## Purpose
Aggregates the shared i.MX clock helper objects into `mxc-clk.o` and wires each SoC-specific clock driver into Kbuild.

## Important APIs/Data Structures
Lists the shared helper sources such as `clk-busy.o`, composite helpers, PLL helpers, gate helpers, and mux helpers under `mxc-clk-objs`. Adds separate `obj-$(CONFIG_...)` entries for SoC-specific drivers like `clk-imx1.o` through `clk-imx35.o` and newer i.MX8/i.MX9 families.

## Control Flow
No runtime logic. Kbuild concatenates the helper object list into `mxc-clk.o` when `CONFIG_MXC_CLK` is enabled and separately links per-SoC objects based on their config symbols.

## Dependencies
Depends on the Kconfig symbols from `Kconfig` and on the source files listed here continuing to compile against the shared `clk.h` API.

## Integration Points
This is the build-time integration hub for the i.MX clock subsystem. It also groups SCU-specific objects into dedicated composite objects for i.MX8QXP paths.

## Risks
Because many helper files are bundled into one `mxc-clk.o`, API changes in shared headers can have wide blast radius. Any omission here can lead to unresolved symbols for SoC drivers that assume a helper is present in the core object.

## Test/Build Signals
The main signal is link success for `mxc-clk.o` and the selected SoC objects under various config combinations, especially `COMPILE_TEST` builds.
