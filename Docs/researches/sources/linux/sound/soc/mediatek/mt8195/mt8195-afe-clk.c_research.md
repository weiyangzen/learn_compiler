# Research: sources/linux/sound/soc/mediatek/mt8195/mt8195-afe-clk.c

## Purpose

`mt8195-afe-clk.c` implements MT8195 AFE clock discovery, generic clock helper wrappers, MCLK source selection, APLL tuner setup, register-access clock sequencing, top clock-gate control, and main AFE clock enable/disable sequencing.

## Important APIs/Data Structures

- `aud_clks[MT8195_CLK_NUM]` maps clock enum IDs from `mt8195-afe-clk.h` to device-tree clock names consumed through `devm_clk_get()`.
- `struct mt8195_afe_tuner_cfg` describes one APLL tuner's divider, reference clock, enable bit, upper-bound field, spinlock, and reference count.
- `mt8195_afe_tuner_cfgs[]` provides tuner definitions for `MT8195_AUD_PLL1` through `MT8195_AUD_PLL5`, although only PLL1 and PLL2 currently have dedicated tuner clock gates in the switch helpers.
- Public helpers include `mt8195_afe_init_clock()`, `mt8195_afe_enable_clk()`, `mt8195_afe_disable_clk()`, prepare/unprepare variants, atomic enable/disable variants, `mt8195_afe_set_clk_rate()`, `mt8195_afe_set_clk_parent()`, `mt8195_afe_enable_main_clock()`, `mt8195_afe_disable_main_clock()`, `mt8195_afe_enable_reg_rw_clk()`, and `mt8195_afe_disable_reg_rw_clk()`.
- MCLK helpers map selector values to clock IDs/rates and pick APLL1 for 8 kHz-family rates or APLL2 otherwise.

## Control Flow

Clock initialization registers audsys clocks, allocates `afe_priv->clk`, fetches every clock named in `aud_clks[]`, and initializes each APLL tuner lock/refcount. Main-clock enable first enables timing-system clocks and top clock gates, sets `AFE_DAC_CON0` bit 0, then enables APLL1 and APLL2 tuners. Main-clock disable unwinds this in reverse: disable APLL2/APLL1 tuners, clear AFE on, then disable top timing gates and clocks.

APLL tuner enable validates the tuner ID, writes default divider/reference/upper-bound fields through regmap, enables associated tuner clocks for PLL1/PLL2, increments the tuner's reference count under `spin_lock_irqsave()`, and sets the tuner enable bit on the first user. Disable decrements under the same lock, clears the enable bit at zero, clamps negative counts back to zero, and disables the associated clocks.

## Dependencies

The implementation depends on Linux common clock APIs, regmap, MT8195 AFE private data from `mt8195-afe-common.h`, register offsets and bit constants from `mt8195-reg.h`, and audsys clock registration from `mt8195-audsys-clk.h`.

## Integration Points

The AFE PCM/platform driver calls `mt8195_afe_init_clock()` during probe to populate `mt8195_afe_private::clk`. DAI drivers use the exported and declared helpers to prepare, enable, set rates, set parents, and query MCLK sources. Regmap writes target AFE registers such as `AFE_APLL_TUNER_CFG`, `AFE_DAC_CON0`, and `ASYS_TOP_CON`, tying clock state to hardware register programming.

## Risks

`mt8195_afe_enable_reg_rw_clk()` ignores individual enable failures, so later register access could occur with a missing clock. Tuner clock helpers only act for PLL1 and PLL2, while tuner configs exist for PLL3-PLL5; callers expecting full tuner-clock behavior for those IDs would get only register programming. Reference counting protects tuner enable bits but does not prevent unbalanced caller sequencing from briefly disabling shared clocks after a failed or duplicate disable. Clock-name ordering must stay synchronized with `MT8195_CLK_*` enum values.

## Test/Build Signals

Build signals include successful linking of `snd-soc-mt8195-afe.o` and exported GPL clock helpers. Runtime signals include all `devm_clk_get()` calls succeeding for the clock names in `aud_clks[]`, successful probe after `mt8195_audsys_clk_register()`, stable main-clock enable/disable across suspend or stream start/stop, correct MCLK parent/rate selection for 48 kHz and 44.1 kHz families, and no regmap access failures after enabling register-read/write clocks.
