# Research: sources/linux/drivers/clk/meson/clk-pll.h

## Purpose
Defines the public configuration schema for generic Meson PLL instances. The header supports both table-driven and range-driven PLLs, optional fractional tuning, init sequences, and a small set of behavioral flags consumed by `clk-pll.c`.

## Important APIs/Data Structures
- `struct pll_params_table`: explicit `m`/`n` pairs for fixed or heavily constrained PLLs.
- `struct pll_mult_range`: multiplier bounds for range-based PLL search.
- `struct meson_clk_pll_data`
  - core control fields: `en`, `m`, `n`, `frac`, `l`, `rst`
  - optional auxiliary fields: `current_en`, `l_detect`
  - init metadata: `init_regs`, `init_count`
  - search metadata: `table`, `range`, `frac_max`
  - behavior flags: `flags`
- `PLL_PARAMS(_m, _n)`: convenience macro for table entries.
- `CLK_MESON_PLL_ROUND_CLOSEST` and `CLK_MESON_PLL_NOINIT_ENABLED`: exported behavior flags.
- `extern const struct clk_ops meson_clk_pll_ro_ops`, `meson_clk_pll_ops`, `meson_clk_pcie_pll_ops`.

## Control Flow
The header has no executable logic. Its structures drive runtime as follows:
1. A SoC file describes register fields, valid parameter search space, and init sequence.
2. That description is attached to a `clk_regmap`.
3. `clk-pll.c` chooses integer/fractional settings, sequences enable/reset, and performs locking based on the fields declared here.

## Dependencies
- `<linux/clk-provider.h>` and `<linux/regmap.h>` for shared kernel clock and register types.
- `parm.h` for Meson register-field descriptors.
- Runtime implementation in `clk-pll.c`.

## Integration Points
- Included by SoC clock-controller files implementing fixed, system, HDMI, PCIe, audio, and general-purpose PLLs.
- Bridges the static SoC clock topology and the reusable Meson PLL engine.
- The separate PCIe ops declaration signals an integration path for PLLs with stricter enable sequencing but shared rate math.

## Risks
- The structure is flexible enough to describe very different PLLs, which is useful but easy to misuse if optional fields are filled incorrectly.
- `frac_max` overrides the implicit `1 << frac.width` scale, so callers must know when hardware uses non-binary fractional denominators.
- A bad mix of `table`, `range`, and flags can compile cleanly while producing incorrect rate-selection behavior at runtime.

## Test/Build Signals
- Build coverage comes from inclusion by SoC files and successful linkage against `clk-pll.c`.
- Runtime signals are correct PLL registration, rate rounding, and enable/lock behavior in the instantiated clocks.
