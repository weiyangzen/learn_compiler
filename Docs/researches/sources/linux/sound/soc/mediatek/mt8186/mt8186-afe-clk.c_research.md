# Research: sources/linux/sound/soc/mediatek/mt8186/mt8186-afe-clk.c

## Purpose
Implements MT8186 AFE clock acquisition, parent switching, APLL enable/disable, clock-gate sequencing, and master-clock setup. It bridges clock names exported by device tree/topckgen/audsys registration to AFE runtime power and DAI clock requirements.

## Important APIs/Data Structures
- `aud_clks[CLK_NUM]` maps local clock IDs to CCF connection names.
- `mt8186_init_clock()` registers audsys gates, allocates `afe_priv->clk`, gets every clock with `devm_clk_get()`, and resolves `apmixedsys`, `topckgen`, and `infracfg` syscon regmaps.
- `mt8186_afe_enable_clock()` and `mt8186_afe_disable_clock()` manage infrastructure, audio mux, audio int bus parent, top audio high parent, and core AFE clock.
- `mt8186_afe_enable_cgs()` and `mt8186_afe_disable_cgs()` enable or disable BCLK/ASRC-style audio clock gates.
- `mt8186_apll1_enable()`, `mt8186_apll2_enable()`, and disable counterparts configure muxes, tuner registers, and 22.5792 MHz or 24.576 MHz engines.
- `mt8186_mck_enable()` and `mt8186_mck_disable()` program I2S/TDM master-clock parent and divider clocks through `mck_div`.

## Control Flow
Probe calls `mt8186_init_clock()` before regmap initialization. Runtime resume calls `mt8186_afe_enable_clock()` and then CG enable; suspend reverses that. DAI code asks for APLL or MCK support as stream rates require it. Rate-family selection is simple: rates divisible by 8000 use APLL2, while 44.1 kHz-family rates use APLL1.

## Dependencies
- Linux CCF APIs: `devm_clk_get()`, `clk_prepare_enable()`, `clk_disable_unprepare()`, `clk_set_parent()`, and `clk_set_rate()`.
- Regmap/syscon phandles named `mediatek,apmixedsys`, `mediatek,topckgen`, and `mediatek,infracfg`.
- MT8186 register definitions for APLL tuner and high-definition engine bits.
- `mt8186_audsys_clk_register()` must run before local `devm_clk_get()` can resolve audsys gate names.

## Integration Points
- Called from the AFE platform probe and runtime PM path in `mt8186-afe-pcm.c`.
- DAI implementations use APLL and MCK helpers for sample-rate-family clocks.
- DAPM clock supplies depend on the registered clock names in `aud_clks`.

## Risks
- Error paths sometimes return immediately after a failed parent switch or divider setup without undoing every earlier enable in the same helper, so callers must treat failures as hardware-state-sensitive.
- Missing clock names in device tree or audsys registration are stored as `NULL`, but later users index `afe_priv->clk[]`; bad DT clock coverage can become a runtime NULL dereference.
- Wrong parent selection can produce subtle pitch/rate drift rather than a clear probe failure.

## Test/Build Signals
- Build signal is successful linking with clock, regmap, syscon, and audsys helper symbols.
- Probe signal is absence of `devm_clk_get` and syscon lookup errors.
- Runtime signals include clean suspend/resume, working 44.1 kHz and 48 kHz family playback/capture, and correct MCLK rates for I2S/TDM consumers.
