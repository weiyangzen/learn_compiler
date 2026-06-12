# Research: sources/linux/drivers/clk/meson/sclk-div.h

## Purpose
This header defines the configuration payload for the Meson sample-clock divider helper and publishes the corresponding `clk_ops`. It is the contract that Meson clock controller description files use when they want `sclk-div.c` behavior.

## Important APIs/Data Structures
`struct meson_sclk_div_data` is the only substantive data structure. It carries the divider field descriptor, optional high-time field descriptor, and cached runtime state (`cached_div` plus `cached_duty`). The header also declares `extern const struct clk_ops meson_sclk_div_ops` for consumers building `struct clk_regmap` nodes.

## Control Flow
There is no executable logic in the header. Its role in control flow is indirect: controller files fill in `meson_sclk_div_data`, assign it to a `clk_regmap`, and the implementation in `sclk-div.c` later interprets those fields during init, recalc, enable, disable, and duty-cycle operations.

## Dependencies
It includes `linux/clk-provider.h` for `struct clk_duty` and `struct clk_ops`, and `parm.h` for the Meson bitfield descriptor type `struct parm`. It assumes inclusion within the Meson clock subsystem, where `clk-regmap` users know how to attach arbitrary per-clock data.

## Integration Points
Any Meson clock driver needing this divider behavior includes the header and embeds an instance of `meson_sclk_div_data` in a `clk_regmap` declaration. The exported ops symbol is resolved from `sclk-div.c`, so both files must be built together in the Meson clock subsystem.

## Risks
The header looks small, but the cached fields are semantically important: omitting initialization or using the structure with the wrong ops would produce stale rates or incorrect duty reporting. Because there is no type-level enforcement tying the header to `meson_sclk_div_ops`, misuse is possible if another ops table is accidentally paired with the same data layout.

## Test/Build Signals
Build-time signals are simple: any source using `meson_sclk_div_data` must compile with the Meson parameter definitions in scope, and the final link must resolve `meson_sclk_div_ops`. Runtime correctness is visible only through the implementation module: proper divider caching, enable/disable encoding, and duty-cycle behavior.
