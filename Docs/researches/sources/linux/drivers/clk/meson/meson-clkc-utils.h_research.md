# Research: sources/linux/drivers/clk/meson/meson-clkc-utils.h

## Purpose
This header provides the shared data structures, probe declarations, and clock-construction macros used across Meson clock controller drivers. It is the main utility interface for building simple gate clocks and standard mux/divider/gate composites on top of `clk-regmap`.

## Important APIs/data structures
- `struct meson_clk_hw_data`: sparse `clk_hw **` array plus `num`, used by clock providers and registration helpers.
- `struct meson_clkc_data`: per-driver payload containing optional `init_regs`, `init_count`, and `hw_clks`.
- Probe/helper declarations:
  - `meson_clk_hw_get()`
  - `meson_clkc_syscon_probe()`
  - `meson_clkc_mmio_probe()`
- Macros:
  - `MESON_PCLK` and `MESON_PCLK_RO`: build single-parent gate clocks.
  - `MESON_COMP_SEL`, `MESON_COMP_DIV`, `MESON_COMP_GATE`: generate the three components of a common composite clock pattern.

## Control flow
1. Driver code instantiates clocks and a `meson_clkc_data` object using the structs/macros declared here.
2. Probe helpers from `meson-clkc-utils.c` read that metadata, register clocks, and export an OF provider.
3. For macro-built composite clocks, rate changes traverse selection, division, and gating stages in the standard CCF order because the macros wire parent-child relationships explicitly.

## Dependencies
- Kernel headers: `of_device.h`, `clk-provider.h`.
- Forward declaration of `struct platform_device`.
- Internal type dependency on `clk-regmap` data structures and ops, even though that header is expected to be included by users.

## Integration points
- Included by nearly every Meson clock controller source in this directory.
- Macro expansions assume standard `clk-regmap` operation symbols such as `clk_regmap_gate_ops`, `clk_regmap_mux_ops`, and `clk_regmap_divider_ops` are visible in the including translation unit.
- `struct meson_clkc_data` is embedded into higher-level descriptors such as `struct meson_aoclk_data`.

## Risks
- Macro usage is convenient but opaque; callers must ensure parent data arrays, tables, flags, and prefixes produce unique symbol names and valid lifetime.
- `MESON_COMP_SEL` computes `num_parents` with `ARRAY_SIZE(_pdata)`, so it expects an actual array expression, not a pointer.
- Because these are macro-generated object definitions, debugging symbol collisions or initializer mistakes can be non-trivial.

## Test/build signals
- Build signal: widespread use means any breakage here fans out across many Meson clock drivers.
- Functional signal: the macros encode common parent-child wiring, so successful clock registration in multiple drivers is indirect evidence the generated structures are correct.
