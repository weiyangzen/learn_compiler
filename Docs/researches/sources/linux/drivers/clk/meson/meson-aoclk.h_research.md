# Research: sources/linux/drivers/clk/meson/meson-aoclk.h

## Purpose
This header defines the shared data contracts between Meson always-on clock controller implementations and the common AO probe helper. It is the small interface layer that lets SoC-specific AO clock descriptions reuse one registration path.

## Important APIs/data structures
- `struct meson_aoclk_data`: immutable description object combining:
  - `const struct meson_clkc_data clkc_data`: embedded common clock provider metadata.
  - `reset_reg`: AO reset register offset.
  - `num_reset`: number of valid reset IDs.
  - `reset`: array of reset bit positions.
- `struct meson_aoclk_reset_controller`: runtime state for the helper, holding `reset_controller_dev`, the matched `meson_aoclk_data`, and a resolved `regmap`.
- `int meson_aoclkc_probe(struct platform_device *pdev)`: shared probe declaration used by AO clock controller drivers.

## Control flow
1. A SoC-specific AO driver instantiates `struct meson_aoclk_data`.
2. It passes `&...clkc_data` as match data through the OF table.
3. `meson_aoclkc_probe()` receives that pointer, reconstructs the containing `meson_aoclk_data`, registers clocks, and then registers resets using `meson_aoclk_reset_controller`.
4. Reset callbacks later dereference the stored `data` and `regmap` to perform hardware operations.

## Dependencies
- Kernel types: `clk-provider.h`, `platform_device.h`, `regmap.h`, `reset-controller.h`.
- Internal Meson support: `clk-regmap.h` and `meson-clkc-utils.h`.

## Integration points
- Included by both generic AO helper code and SoC-specific AO implementations such as `gxbb-aoclk.c`.
- Embeds `meson_clkc_data`, so it depends on the utility layer’s provider-registration semantics and object layout.

## Risks
- The API relies on `meson_clkc_data` being the first field in `struct meson_aoclk_data`; helper code uses `container_of()` on that assumption.
- `num_reset` is typed as `int` while counts are effectively non-negative; misuse would be a logic bug rather than a type-checked failure.
- Because the header exposes raw arrays and offsets, correctness depends entirely on static initializers in SoC-specific drivers.

## Test/build signals
- Build signal: compilation of AO drivers confirms struct members and the `meson_aoclkc_probe()` prototype remain stable.
- Integration signal: any layout or type change here would break `container_of()` usage in `meson-aoclk.c` and require synchronized updates across AO drivers.
