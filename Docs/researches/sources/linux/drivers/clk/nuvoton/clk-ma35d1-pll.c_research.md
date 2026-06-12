# Research: sources/linux/drivers/clk/nuvoton/clk-ma35d1-pll.c

## Purpose
Supplies the PLL-specific math and `clk_ops` for MA35D1, covering the special SMIC CAPLL path plus the integer, fractional, and spread-spectrum variants used by the other PLLs.

## Important APIs/Data Structures
- `struct ma35d1_clk_pll` stores the PLL ID, mode, and the three control-register bases.
- `ma35d1_calc_smic_pll_freq()` and `ma35d1_calc_pll_freq()` decode hardware register state into output rates.
- `ma35d1_pll_find_closest()` brute-forces valid `m`, `n`, and `p` settings inside the documented reference, VCO, and output constraints.
- `ma35d1_clk_pll_set_rate()`, `ma35d1_clk_pll_recalc_rate()`, and `ma35d1_clk_pll_determine_rate()` implement the public rate path.
- `ma35d1_reg_clk_pll()` exports registration and chooses mutable versus fixed-rate ops based on PLL ID.

## Control Flow
Registration creates a device-managed `clk_hw` per PLL. For mutable PLLs, `determine_rate` and `set_rate` search for valid divider tuples, encode mode-specific fields such as spread-spectrum slope and rate, and write the three control registers. `prepare` and `unprepare` simply clear or set the power-down bit in `CTL1`.

## Dependencies
Depends on `dt-bindings/clock/nuvoton,ma35d1-clk.h` for PLL IDs, common clock framework rate-request plumbing, bitfield helpers, and direct MMIO access.

## Integration Points
The top-level MA35D1 provider calls `ma35d1_reg_clk_pll()` for CAPLL, DDRPLL, APLL, EPLL, and VPLL. These PLL outputs then become parents for the many muxes, fixed factors, and gates defined in `clk-ma35d1.c`.

## Risks
`ma35d1_pll_find_closest()` does an exhaustive search over large ranges, so subtle constraint bugs can still produce a mathematically valid but electrically unsupported tuple. CAPLL and DDRPLL are intentionally registered with fixed-rate ops, which means callers cannot correct a bad bootloader-programmed value through CCF later.

## Test/Build Signals
Build coverage is `CONFIG_CLK_MA35D1`. Runtime validation should compare reported rates against hardware defaults, exercise mutable PLL set-rate paths on APLL/EPLL/VPLL, and confirm prepare/unprepare toggles power state without breaking downstream consumers.
