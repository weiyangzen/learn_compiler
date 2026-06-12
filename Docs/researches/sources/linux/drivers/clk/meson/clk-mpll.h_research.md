# Research: sources/linux/drivers/clk/meson/clk-mpll.h

## Purpose
Declares the configuration structure and feature flags for Meson MPLL clocks. The header gives SoC clock-description files a reusable schema for describing fractional MPLL control fields and initialization requirements while keeping the arithmetic and register programming in `clk-mpll.c`.

## Important APIs/Data Structures
- `struct meson_clk_mpll_data`
  - `sdm`, `sdm_en`: fractional numerator field and its enable bit.
  - `n2`: integer divider field.
  - `ssen`: optional spread-spectrum control.
  - `misc`: optional always-on or magic control bit.
  - `init_regs`, `init_count`: initialization script applied during clock init.
  - `flags`: per-instance behavior selection.
- `CLK_MESON_MPLL_ROUND_CLOSEST`: enables closest-rate rounding instead of upward bias.
- `CLK_MESON_MPLL_SPREAD_SPECTRUM`: requests spread-spectrum enable during init.
- `extern const struct clk_ops meson_clk_mpll_ro_ops` and `meson_clk_mpll_ops`: exported ops implemented in `clk-mpll.c`.

## Control Flow
The header itself has no executable flow. It shapes runtime indirectly:
1. SoC files populate `meson_clk_mpll_data`.
2. The populated structure is attached to a `clk_regmap`.
3. `clk-mpll.c` later reads those descriptors to initialize hardware, round rates, and program fields.

## Dependencies
- `<linux/clk-provider.h>` for `struct clk_ops`.
- `<linux/spinlock.h>` and `parm.h` because MPLL descriptions rely on standard kernel clock types and Meson field descriptors.
- Runtime implementation in `clk-mpll.c`.

## Integration Points
- Included by SoC controller files such as `g12a.c`.
- Lets each SoC instance opt into optional spread-spectrum or custom register-init behavior without duplicating MPLL arithmetic.
- Fits into the broader Meson clock stack through `struct clk_regmap` and the common clock framework.

## Risks
- Several fields are optional-by-convention rather than by strong typing, so callers must know when `ssen` or `misc` are applicable.
- The meaning of `flags` is compact but subtle; wrong flag selection changes rate rounding or hardware init behavior.
- Bad `init_regs` contents are especially risky because the implementation trusts the sequence and writes it directly.

## Test/Build Signals
- Build signals are successful inclusion by SoC files and linkage with the exported MPLL ops.
- Runtime signals depend on proper MPLL initialization and correct fractional-rate synthesis in the consuming clock trees.
