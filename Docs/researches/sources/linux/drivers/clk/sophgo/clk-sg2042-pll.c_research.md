# Research: sources/linux/drivers/clk/sophgo/clk-sg2042-pll.c

## Purpose
Implements the SG2042 PLL clock provider, including PLL rate calculation, best-setting search, enable/disable sequencing, and provider registration.

## Important APIs/Data Structures
- `struct sg2042_pll_clock` stores register offsets, status bits, enable bits, base pointer, and shared spinlock.
- `struct sg2042_pll_ctrl` represents a decoded PLL programming tuple: output frequency, `fbdiv`, `postdiv1`, `postdiv2`, and `refdiv`.
- Key helpers:
  - `sg2042_pll_ctrl_encode()` / `sg2042_pll_ctrl_decode()`
  - `sg2042_pll_recalc_rate()`
  - `sg2042_pll_get_postdiv_1_2()`
  - `sg2042_get_pll_ctl_setting()`
  - `sg2042_pll_enable()`
- Exports `sg2042_clk_pll_ops` and a read-only variant for fixed PLLs.

## Control Flow
Probe allocates `sg2042_clk_data`, maps the SYS_CTRL register block, registers the static PLL descriptors, and publishes the onecell provider. Runtime rate queries decode the packed control register. Rate determination searches valid `refdiv` and `fbdiv` ranges, computes acceptable post-divider combinations, and picks the closest legal output. Rate updates take the shared lock, disable the PLL output, compute and write the new encoded control value, then re-enable after lock/update polling.

## Dependencies
- DT binding IDs from `sophgo,sg2042-pll.h`.
- Shared provider state from `clk-sg2042.h`.
- Three 25 MHz oscillator-derived firmware parents are assumed by the help text and clock descriptors.
- Uses MMIO polling and kernel 64-bit division helpers.

## Integration Points
- Binds to `compatible = "sophgo,sg2042-pll"`.
- Provides upstream PLL clocks consumed by `clk-sg2042-clkgen.c`.
- Exposes both writable and read-only PLL outputs depending on hardware policy.

## Risks
- PLL search logic assumes a fixed 25 MHz reference and rejects anything else.
- Reprogramming disables the PLL output first; if a consumer lacks tolerance for that transition, rate changes can be disruptive.
- The file currently contains duplicated local declarations in the extracted snapshot, which is a code-quality warning signal for maintenance.

## Test/Build Signals
- Build signal: standalone platform driver selected by `CONFIG_CLK_SOPHGO_SG2042_PLL`.
- Runtime signals: warnings on lock/update polling failures and on inability to find a valid PLL setting.
- No dedicated tests exist; validation is successful provider registration and stable downstream clocks.
