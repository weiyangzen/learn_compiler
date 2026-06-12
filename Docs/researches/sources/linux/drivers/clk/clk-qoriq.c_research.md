# Research: sources/linux/drivers/clk/clk-qoriq.c

## Purpose
This is the large early-boot clock generator driver for multiple Freescale/NXP QorIQ SoCs. It builds a clock tree from sysclk/coreclk inputs, PLL multiplier registers, SoC-specific mux topology tables, and a small amount of device-configuration state from GUTS, then exposes both modern and legacy OF clock-provider interfaces.

## Important APIs/Data Structures
The global `struct clockgen` is the runtime singleton holding mapped registers, PLL divider clocks, cmux clocks, hardware-accelerator muxes, and FMan outputs. Static `struct clockgen_chipinfo` entries describe each SoC family, while `struct clockgen_muxinfo` and `struct clockgen_sourceinfo` encode valid parent selections and restrictions such as `CLKSEL_80PCT`. Registration relies on fixed-factor clocks via `clk_register_fixed_factor()`, custom mux `clk_hw` objects in `struct mux_hwclock`, `clk_register_clkdev()`, and OF providers added by `of_clk_add_provider()`.

## Control Flow
`clockgen_init()` or one of the legacy `CLK_OF_DECLARE()` hooks ultimately calls `_clockgen_init()`. Initialization maps the clockgen registers, selects the matching `chipinfo`, optionally maps GUTS, creates `cg-sysclk` and `cg-coreclk` wrappers for input clocks, derives PLL divider clocks from hardware multiplier registers, and builds per-core/peripheral muxes using the static topology tables. If present, SoC-specific `init_periph` callbacks derive FMan or hardware-accelerator outputs from reset-configuration bits. Finally the file registers the main provider and optionally queues a `qoriq-cpufreq` platform device for non-legacy trees.

## Dependencies
The code depends heavily on OF early clock declaration, raw MMIO access, the common clock framework, QorIQ dt-bindings, optional PPC SVR helpers for erratum A4510 handling, and GUTS register layouts from `linux/fsl/guts.h`. It also assumes valid DT or child nodes for sysclk/coreclk discovery.

## Integration Points
This driver is integrated through a wide set of compatible strings such as `fsl,qoriq-clockgen-1.0`, `fsl,ls1028a-clockgen`, and several legacy `qoriq-sysclk/core-pll/core-mux` nodes. Consumers can request clocks by `(type, index)` phandle tuples defined in `fsl,qoriq-clockgen.h`. The cpufreq subsystem also observes it indirectly through the optional `qoriq-cpufreq` device registration.

## Risks
The implementation is global and singleton-based, so it is not designed for multiple independent instances. Large amounts of topology are encoded as static tables, making maintenance error-prone across SoC variants. Legacy support adds complexity and ordering assumptions, and `_clockgen_init()` relies on current hardware parent selections to infer allowable core frequencies, which can exclude or mischaracterize options if reset state is unexpected.

## Test/Build Signals
This file is built around `CLK_OF_DECLARE()` and `device_initcall()` rather than a normal probeable module path, which is a strong signal that it must function during early clock discovery. Runtime evidence of correctness includes successful provider creation, valid named PLL/cmux outputs, and cpufreq device creation when expected. There are no dedicated tests; verification is mostly by successful boot and plausible per-SoC clock rates.
