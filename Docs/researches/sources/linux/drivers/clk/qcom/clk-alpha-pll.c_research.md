# Research: sources/linux/drivers/clk/qcom/clk-alpha-pll.c

## Purpose
- Implements Qualcomm alpha PLL support for many hardware generations behind one shared driver.
- Provides enable, disable, rate calculation, rate programming, post-divider handling, and one-time configuration helpers for default, Huayra, Fabia, Trion, Lucid, Zonda, Stromer, Pongo, Rivian, Regera, and related PLL variants.
- Acts as the central exported clock primitive used by SoC-specific clock controller drivers.

## Important APIs/Data Structures
- `clk_alpha_pll_regs` maps logical register roles to per-variant offsets and is the key indirection that lets one implementation handle many PLL layouts.
- `clk_alpha_pll_configure()`, `clk_trion_pll_configure()`, `clk_fabia_pll_configure()`, `clk_zonda_pll_configure()`, `clk_lucid_evo_pll_configure()`, and similar helpers write static bring-up state for variant families.
- Exported `clk_ops` tables such as `clk_alpha_pll_ops`, `clk_alpha_pll_hwfsm_ops`, `clk_alpha_pll_trion_ops`, `clk_alpha_pll_fabia_ops`, `clk_alpha_pll_zonda_ops`, and `clk_alpha_pll_slew_ops` define the CCF-facing behavior used by board and controller drivers.
- Internal helpers like `alpha_pll_round_rate()`, `alpha_pll_find_vco()`, `clk_alpha_pll_update_configs()`, and `__clk_alpha_pll_update_latch()` encapsulate fractional math, VCO selection, dynamic reprogramming, and latch/update sequencing.

## Control Flow
- Configuration entry points write L/alpha/config/test/user registers, then optionally enable FSM mode or put the PLL into a known standby/reset state depending on the hardware family.
- Standard enable flow reads `PLL_MODE`, handles FSM-vote mode specially, clears bypass, deasserts reset, waits for lock, and finally enables output control.
- Rate changes generally round the requested rate into `(L, alpha)` form, optionally validate the VCO range, update registers, and trigger either a dynamic latch/update path or a full re-enable sequence.
- Variant-specific paths override the generic flow where hardware semantics differ, such as Huayra two's-complement alpha handling, Fabia/Lucid/Trion opmode sequencing, Zonda CFA lock polling, or Stromer slew updates.
- Post-divider ops read and write divider encodings from `PLL_USER_CTL`, using either power-of-two logic or explicit divider tables for newer families.

## Dependencies
- Relies on Linux CCF interfaces from `<linux/clk-provider.h>` and regmap I/O from `<linux/regmap.h>`.
- Uses common QCOM helpers from `common.h`, especially FSM programming and wait/poll utilities.
- Consumes type definitions and configuration payloads from `clk-alpha-pll.h`.
- Depends on kernel delay and math helpers for microsecond waits and fixed-point fractional calculations.

## Integration Points
- SoC clock drivers embed `struct clk_alpha_pll`, choose a register map from `clk_alpha_pll_regs`, assign one of the exported `clk_ops`, and call the appropriate configure helper during probe.
- `qcom_clk_alpha_pll_configure()` is a late-binding dispatcher that selects the correct configure routine from the PLL type stored in the register map pointer.
- Consumers often pair these PLLs with fixed-factor or explicit post-divider clocks and may use FSM-vote mode through `clk_regmap` enable bits rather than direct mode-bit sequencing.
- CPU and fabric drivers in the same directory use this file heavily for MSM8996-class clock trees.

## Risks
- Variant support is register-layout sensitive; a wrong `regs` table or wrong `clk_ops` choice can silently write valid-looking values into the wrong registers.
- Dynamic update paths assume the hardware supports latch/update semantics and that VCO range does not change mid-slew; violating those assumptions can leave the PLL unstable.
- Some configure paths intentionally skip reconfiguration if firmware left a PLL enabled to avoid wedging downstream RCGs, which means driver state can inherit bootloader programming.
- Many paths rely on bounded busy-wait loops; lock failures produce warnings or errors but still expose tight hardware timing dependencies.

## Test/Build Signals
- Exports a large number of symbols with `EXPORT_SYMBOL_GPL`, indicating it is a shared library layer rather than a standalone driver.
- No direct unit tests exist in the file; validation is mainly by compile coverage, probe success in dependent drivers, and runtime lock/update behavior.
- Build health depends on matching declarations in `clk-alpha-pll.h` and helper availability from `common.h`.
- Runtime signals include successful lock polling, absence of latch/update warnings, and correct CCF rate propagation through parent and post-divider clocks.
