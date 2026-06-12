# Research: sources/linux/sound/soc/mediatek/mt8365/mt8365-afe-clk.c

## Purpose

This source file implements MT8365 AFE clock control. It resolves named clocks from device tree, provides clock rate and parent helpers, reference-counts top-level audio clock gates, reference-counts the global AFE-on bit, and manages APLL tuner/engine companion settings.

## Important APIs/Data Structures

- `aud_clks[]` maps `MT8365_CLK_*` enum values to clock names such as `top_audio_sel`, I2S master clocks, `engen1`, `engen2`, `aud1`, `aud2`, and `top_clk26m_clk`.
- `mt8365_afe_init_audio_clk()` fills `mt8365_afe_private.clocks[]` with `devm_clk_get()`.
- `mt8365_afe_set_clk_rate()` and `mt8365_afe_set_clk_parent()` wrap common clock framework calls with device logging.
- `mt8365_afe_enable_top_cg()` and `mt8365_afe_disable_top_cg()` update top clock-gate bits with per-gate reference counts.
- `mt8365_afe_enable_main_clk()` and `mt8365_afe_disable_main_clk()` sequence the top audio selector, AFE top gate, and AFE-on bit.
- `mt8365_afe_enable_apll_associated_cfg()` and `mt8365_afe_disable_apll_associated_cfg()` control ENGEN clocks, 22M/24M gates, HD engine bits, and APLL tuner state.

## Control Flow

Initialization reads all clocks in enum order and returns immediately on the first missing clock. Runtime users typically call `mt8365_afe_enable_main_clk()` before programming audio registers; that prepares `top_audio_sel`, enables the AFE top CG, and sets `AFE_DAC_CON0` bit 0 through `mt8365_afe_enable_afe_on()`. Disable reverses that order.

Top clock-gate helpers translate a `MT8365_TOP_CG_*` ID to a register and mask, then guard reference-count mutation with `afe_ctrl_lock`. Only the first enable writes the on value, and only the final disable writes the off value. AFE-on uses the same lock and first/last reference-count pattern. APLL tuner access uses `afe_clk_mutex` because tuner registers are shared by multiple users and may sleep around clock-framework calls.

## Dependencies

This file depends on `mt8365-afe-clk.h` for exported prototypes, `mt8365-afe-common.h` for enum IDs and private state, and MT8365 register macros for masks and offsets. It also depends on Linux common clock framework APIs, regmap, device-managed resource helpers, and locking primitives.

## Integration Points

- `mt8365-afe-pcm.c` calls clock initialization during probe, sets `top_audio_sel` to the 26 MHz parent, and uses main clock helpers around FE setup, suspend/resume, and register initialization.
- ADDA, DMIC, I2S, PCM, and TDM DAI code use top CG and APLL helpers around stream startup/shutdown and sample-clock setup.
- The reference counters live in `struct mt8365_afe_private`, so all MT8365 sub-DAIs share one clock-gating state.

## Risks

- `mt8365_afe_enable_top_cg()` and disable index `top_cg_ref_cnt[cg_type]` before validating `cg_type`; invalid IDs can corrupt memory.
- The disable path decrements before underflow correction, so double-disable calls are tolerated but indicate lifecycle bugs.
- `mt8365_afe_enable_apll_associated_cfg()` logs ENGEN clock-enable failures but returns success, which can hide clock setup failures from callers.
- `mt8365_afe_emi_clk_on()` and `_off()` are stubs, so FE fallback to external memory does not currently add real EMI clock control in this file.

## Test/Build Signals

- Build coverage should catch mismatches between clock enum size and `aud_clks[]`.
- Probe on hardware or a DT validation run must confirm all clock names exist.
- Runtime validation should exercise overlapping streams to confirm reference counts keep shared gates on until the last user stops.
- APLL paths need sample-rate tests in both 44.1 kHz-family and 48 kHz-family configurations because they use different ENGEN/tuner paths.
