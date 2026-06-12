# Research: sources/linux/drivers/clk/keystone/pll.c

## Purpose
This file implements Keystone PLL-related clocks using direct DT-described MMIO register blocks. It supports reading effective PLL output rates, registering main and secondary PLLs, and creating simple divider and mux clocks attached to the same DT-described PLL complex.

## Important APIs and data structures
- `struct clk_pll_data` captures the register addresses and masks needed to decode a PLL multiplier, pre-divider, and post-divider.
- `struct clk_pll` wraps `clk_hw` plus that PLL metadata.
- `clk_pllclk_recalc()` reads live registers and computes the resulting rate from parent rate, multiplier, pre-divider, and post-divider.
- `_of_pll_clk_init()` is the central DT parsing helper for both main PLL and non-main PLL variants.
- `of_pll_div_clk_init()` and `of_pll_mux_clk_init()` register DT-described divider and mux leaf clocks.

## Control flow
- `CLK_OF_DECLARE` hooks initialize three categories: normal PLLs, main PLLs with a separate multiplier register, and simple divider/mux children.
- `_of_pll_clk_init()` maps the needed registers, decides whether the PLL has a fixed post-divider, an output-divider register, or od bits embedded in the control register, then registers the PLL clock and publishes it as an OF provider.
- Runtime rate queries only implement `recalc_rate`; this driver does not support rate changes.
- Divider and mux helper init paths read generic DT properties like `bit-shift` and `bit-mask`, then register framework-standard divider or mux clocks.

## Dependencies
- Common clock framework and OF MMIO mapping.
- Keystone PLL register layout.
- DT properties such as `reg-names`, `fixed-postdiv`, `bit-shift`, and `bit-mask`.

## Integration points
- Compatible strings include `ti,keystone,pll-clock`, `ti,keystone,main-pll-clock`, `ti,keystone,pll-divider-clock`, and `ti,keystone,pll-mux-clock`.
- Exports providers through `of_clk_add_provider()` for each initialized node.
- Works alongside `gate.c` under the `COMMON_CLK_KEYSTONE` configuration.

## Risks
- The driver is read-only from the common clock perspective, so firmware or bootloader misprogramming is surfaced but not corrected.
- Error paths after some `of_iomap()` calls do not aggressively unwind every mapping, reflecting the early-init style of the driver.
- The DT contract is strict; wrong `reg-names` or masks yield missing providers rather than recoverable partial functionality.

## Test/build signals
- Build signal is successful registration of all four DT init entry points.
- Runtime signal is accurate `recalc_rate()` values and successful creation of mux/divider children from DT.
- Good validation compares computed rates against known board PLL settings and ensures no early-init mapping or provider-registration errors appear.
