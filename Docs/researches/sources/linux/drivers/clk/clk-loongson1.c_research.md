# Research: sources/linux/drivers/clk/clk-loongson1.c

## Purpose
Implements early DT clock providers for Loongson-1 LS1B and LS1C SoCs. The file declares the fixed clock topology in static objects, computes PLL/divider rates from MMIO registers, and registers the resulting onecell providers during boot.

## Important APIs/data structures
- `struct ls1x_clk`: generic clock object carrying MMIO base/offset plus either PLL or divider metadata.
- `struct ls1x_clk_pll_data` and `struct ls1x_clk_div_data`: parameter blocks for rate formulas and divider programming.
- Macros `LS1X_CLK_PLL` and `LS1X_CLK_DIV`: define static clock objects and their `clk_init_data`.
- `ls1b_clk_hw_data` and `ls1c_clk_hw_data`: sparse onecell provider arrays for the two SoC families.

## Control flow
- Static declarations describe each topology:
  LS1B has PLL -> CPU/DC/AHB dividers -> APB fixed factor;
  LS1C has PLL -> CPU/DC dividers, CPU-derived AHB divider with a table, and APB fixed factor.
- `ls1x_clk_init()` maps the register block from DT, patches each non-APB `struct ls1x_clk` with the runtime MMIO address, registers every populated `clk_hw`, and exposes the onecell provider.
- PLL rate calculation adds fixed/int/fractional components from the register, multiplies by the parent `xtal`, and right-shifts by the configured scale.
- Divider rate setting temporarily bypasses the clock, updates the divider field under a spinlock, then restores the normal path.
- `ls1b_clk_init()` and `ls1c_clk_init()` simply select the appropriate static topology for `CLK_OF_DECLARE`.

## Dependencies
- Common clock framework divider helpers and fixed-factor helper macros.
- Raw MMIO and DT mapping helpers.
- Spinlock protection for divider register updates.

## Integration points
- Parents are wired through static `parent_hws` or the external firmware-named `"xtal"` parent.
- Registration is early-boot only via `CLK_OF_DECLARE`, not a normal module/platform driver path.
- DT consumers resolve clocks through `of_clk_hw_onecell_get`.

## Risks
- Static global clock objects mean the implementation assumes a single instance per compatible.
- Partial registration failure triggers manual unwind, but the mapped register base is shared across statically defined objects, so maintenance must preserve that ordering carefully.
- PLL bit extraction uses `GENMASK(shift + width, shift)` in `ls1x_pll_rate_part()`, which is easy to misread and should be verified against hardware encodings when modified.

## Test/build signals
- Early DT hooks for both `loongson,ls1b-clk` and `loongson,ls1c-clk`.
- No local tests; confidence derives from the compact static topology and reuse of CCF divider helpers.
