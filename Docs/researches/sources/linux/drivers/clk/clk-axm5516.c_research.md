# Research: sources/linux/drivers/clk/clk-axm5516.c

## Purpose
Provides clock registration for the LSI Axxia AXM5516 platform, modeling PLL outputs, simple dividers, and read-only mux selections over a regmap-backed MMIO window.

## Important APIs/Data Structures
- Base wrapper `struct axxia_clk`.
- Specialized wrappers `struct axxia_pllclk`, `struct axxia_divclk`, and `struct axxia_clkmux`.
- Recalc/get-parent ops: `axxia_pllclk_recalc()`, `axxia_divclk_recalc_rate()`, and `axxia_clkmux_get_parent()`.
- Static clock objects for all PLLs, dividers, and mux outputs.
- Lookup/export helpers `axmclk_clocks[]`, `of_clk_axmclk_get()`, and `axmclk_probe()`.

## Control Flow
Probe maps the resource, creates a regmap, writes that regmap pointer into every static clock object, registers each `clk_hw`, and installs an OF provider that indexes into `axmclk_clocks[]`. Runtime behavior is intentionally small: PLL and divider clocks only support `recalc_rate`, while mux clocks only report the currently selected parent index by reading selection bits from the regmap.

## Dependencies
- Regmap MMIO backend, platform driver framework, OF provider support, and CCF.
- `dt-bindings/clock/lsi,axm5516-clks.h` for public clock IDs.

## Integration Points
- Compatible string `lsi,axm5516-clks`.
- Exposes a fixed set of indexed clock IDs through `of_clk_axmclk_get()`.
- Uses `core_initcall()` instead of module autoload timing for registration.

## Risks
- The file uses static global clock objects shared across probes, so it implicitly assumes one device instance.
- Muxes and dividers are read-only from CCF’s perspective; consumers cannot request retuning through this driver.
- Parent name arrays intentionally repeat some divider parents to match hardware selector values, which is easy to misread.

## Test/Build Signals
- Built as a platform driver registered at `core_initcall` time.
- No dedicated tests.
- Runtime signal is `pr_info("axmclk: supporting %zu clocks")` plus successful provider registration.
