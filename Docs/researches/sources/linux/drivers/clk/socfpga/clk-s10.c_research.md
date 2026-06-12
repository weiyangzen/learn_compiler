# Research: sources/linux/drivers/clk/socfpga/clk-s10.c

## Purpose
Implements the Stratix 10 clock-manager driver for the SoCFPGA clock subsystem. The file describes the full clock tree with parent tables and per-clock metadata, then instantiates PLL, peripheral, counter, and gate clocks into a `clk_hw_onecell_data` provider for device tree consumers.

## Important APIs/Data Structures
- `struct stratix10_clock_data` carries the MMIO base and onecell clock array published to consumers.
- `struct stratix10_pll_clock`, `struct stratix10_perip_c_clock`, `struct stratix10_perip_cnt_clock`, and `struct stratix10_gate_clock` model different hardware clock types.
- Static `clk_parent_data` arrays such as `pll_mux`, `cntr_mux`, and `noc_mux` encode parent relationships by firmware clock name.
- Registration helpers `s10_register_pll()`, `s10_register_periph()`, `s10_register_cnt_periph()`, and `s10_register_gate()` are the real constructors for `clk_hw` objects.
- `of_clk_add_hw_provider()` exports the assembled onecell provider.

## Control Flow
The file is table-driven. Static arrays define all supported clocks and their register offsets, divisors, bypass bits, and parent muxes. `s10_clkmgr_probe()` calls `s10_clkmgr_init()`, which maps the register block, allocates `struct stratix10_clock_data`, initializes every slot to `ERR_PTR(-ENOENT)`, then registers PLLs, fixed peripheral clocks, counter-style peripheral clocks, and gate clocks in that order. Each registration helper loops over its descriptor array and stores the returned `clk_hw` into the indexed onecell slot. Finally the driver publishes the provider. Driver registration is done from `core_initcall(s10_clk_init)`, so the clock provider comes up early in boot.

## Dependencies
- Linux common clock framework headers and helpers.
- Device tree binding IDs from `dt-bindings/clock/stratix10-clock.h`.
- Type definitions and constructor prototypes from `stratix10-clk.h`.
- MMIO resource mapping via `devm_platform_ioremap_resource()`.

## Integration Points
- Binds to `compatible = "intel,stratix10-clkmgr"`.
- Supplies named clocks like `main_pll`, `mpu_clk`, `sdmmc_clk`, and `usb_clk` to other SoCFPGA drivers through DT clock references.
- Assumes the low-level `s10_register_*` helpers interpret register offsets consistently with this file’s tables.

## Risks
- The driver keeps going after individual clock-registration failures, so consumers may see sparse providers rather than probe failure.
- The clock tree is encoded in large static tables; a bad offset, parent list, or bypass bit silently mis-models hardware.
- The file uses early init registration, so ordering bugs with prerequisite firmware clocks can surface at boot time rather than module load time.

## Test/Build Signals
- Build signal: platform driver plus `core_initcall`, with no module boilerplate, indicating built-in early-init usage.
- Runtime signal: per-clock failures emit `pr_err()` with the clock name.
- No self-tests are present; practical validation is successful provider registration and correct downstream clock lookups/rates on Stratix 10 hardware or DT-based compile coverage.
