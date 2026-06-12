# Research: sources/linux/sound/soc/mediatek/mt8188/mt8188-afe-clk.c

## Purpose
`mt8188-afe-clk.c` is the MT8188 ASoC AFE clock-control implementation. It registers the internal audsys gate clocks, obtains all top-level and audsys clock handles, manages APLL tuner reference counts, selects APLL parents for audio domains, and exposes helper routines used by DAI and platform code to enable clocks, set rates, set parents, and turn AFE register/main clocks on or off.

## Important APIs and Data Structures
- `aud_clks[MT8188_CLK_NUM]` maps local `MT8188_CLK_*` ids to clock names consumed by `devm_clk_get()`.
- `struct mt8188_afe_tuner_cfg` describes each APLL tuner register layout: divider, reference clock select, enable bit, upper bound, a spinlock, and a software `ref_cnt`.
- `mt8188_afe_init_clock()` registers audsys gates through `mt8188_audsys_clk_register()`, allocates `mt8188_afe_private::clk`, resolves all clock handles, and initializes tuner locks/reference counts.
- Exported/general helpers include `mt8188_afe_enable_clk()`, `mt8188_afe_disable_clk()`, `mt8188_afe_set_clk_rate()`, `mt8188_afe_set_clk_parent()`, `mt8188_apll1_enable()/disable()`, `mt8188_apll2_enable()/disable()`, `mt8188_afe_enable_main_clock()`, and `mt8188_afe_enable_reg_rw_clk()`.
- MCLK/APLL selection helpers translate rates and names into `MT8188_MCK_SEL_*`, `MT8188_CLK_*`, or `MT8188_AUD_PLL*` ids.

## Control Flow
Clock initialization starts with audsys gate registration, then `devm_clk_get()` walks every entry in `aud_clks`. APLL tuner setup is split into initialization, register programming, tuner clock enable/disable, and refcounted tuner enable/disable protected by a per-tuner spinlock. APLL1 enable turns on the APLL1 divider, parents `top_a1sys_hp` to it, enables tuner logic, and then enables A1SYS timing; failures unwind in reverse. APLL2 enable uses the APLL2 tuner and A2SYS timing path. Register read/write clocks enable local bus, intbus, ADSP audio 26M, AFE, A1SYS HP, and A1SYS clocks. Main clock control sets the 26M timing top clock gate and `AFE_DAC_CON0` AFE-on bit.

## Dependencies
This file depends on Linux common clock APIs, regmap, `mt8188-afe-common.h` for `struct mt8188_afe_private` and top clock-gate ids, `mt8188-afe-clk.h` for local ids/prototypes, `mt8188-audsys-clk.h` for audsys gate registration, and `mt8188-reg.h` for register and bit definitions. It expects `afe->platform_priv` to point to an initialized `struct mt8188_afe_private` and `afe->regmap` to be available for tuner and AFE register updates.

## Integration Points
`mt8188_afe_init_clock()` is called from the AFE platform probe before DAIs are registered. DAI files call the generic helpers for DAPM clock events: eTDM uses APLL and MCLK helpers, DMIC uses direct audsys gate toggles, and ADDA/PCM rely on clock supplies registered through audsys gates. Runtime PM uses `mt8188_afe_enable_reg_rw_clk()`, `mt8188_afe_disable_reg_rw_clk()`, `mt8188_afe_enable_main_clock()`, and `mt8188_afe_disable_main_clock()`.

## Risks
- `mt8188_afe_disable_apll_tuner()` decrements `ref_cnt` before clamping negative values, so mismatched disable calls can still run clock-disable paths even after underflow correction.
- Several internal enable paths ignore return values from lower-level clock enables, especially in tuner clock enable/disable and register read/write clock setup, which can hide partial enable failures.
- `mt8188_get_apll_by_name()` defaults every non-APLL1 name to APLL2, making route-name typos hard to diagnose.
- The `aud_clks` name table must stay aligned with `MT8188_CLK_*`; missing or renamed device-tree clocks will fail probe.

## Test and Build Signals
Build coverage comes from compiling the MT8188 ASoC driver with common clock, regmap, and MediaTek sound support. Runtime validation should include probe success, runtime suspend/resume with regcache sync, playback/capture paths that exercise APLL1 and APLL2, and eTDM MCLK rate changes. Kernel logs from `dev_err()` in `mt8188_afe_init_clock()` are the main immediate signal for missing clock names or failed audsys gate registration.
