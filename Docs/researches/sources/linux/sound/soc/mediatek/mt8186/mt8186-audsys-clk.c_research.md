# Research: sources/linux/sound/soc/mediatek/mt8186/mt8186-audsys-clk.c

## Purpose
Registers MT8186 audio-system gate clocks backed by AFE audio-top registers, then exposes clock lookups so AFE and DAPM code can resolve named clock supplies through the common clock framework.

## Important APIs/Data Structures
- `struct afe_gate` describes each gate ID, name, parent name, register offset, bit, clock flags, and gate flags.
- Gate macros `GATE_AFE_FLAGS`, `GATE_AFE`, `GATE_AUD0`, `GATE_AUD1`, and `GATE_AUD2` build table entries for `AUDIO_TOP_CON0/1/2`.
- `aud_clks[CLK_AUD_NR_CLK]` defines gates for AFE, APLL22M/24M, tuners, TDM, ADC/DAC, I2S BCLKs, ASRCs, high-resolution clocks, ADDA6, third DAC, and ETDM BCLKs.
- `mt8186_audsys_clk_register()` registers each gate using `clk_register_gate()`, creates a `clk_lookup`, and stores it in `afe_priv->lookup`.
- `mt8186_audsys_clk_unregister()` unregisters gates and drops clkdev lookups through a devm action.

## Control Flow
Clock initialization calls `mt8186_audsys_clk_register()` before resolving clock names with `devm_clk_get()`. Registration allocates lookup storage, iterates over every gate descriptor, registers a gate clock at `afe->base_addr + gate->reg`, creates a lookup using the AFE device name, and installs a devm cleanup action. Cleanup unregisters every stored gate and drops the corresponding lookup.

## Dependencies
- Linux CCF provider APIs, `clkdev`, and raw gate-clock registration.
- `mt8186-audsys-clkid.h` for gate IDs and `mt8186-reg.h` for audio-top register offsets.
- `struct mt8186_afe_private` storage from the common header.

## Integration Points
- Called by `mt8186_init_clock()` in the AFE clock module.
- Supplies names later used by `devm_clk_get()` and DAPM `SND_SOC_DAPM_CLOCK_SUPPLY()` widgets.
- Uses AFE MMIO base before regmap is active, so it integrates directly with clock gate bits in audio-top registers.

## Risks
- Gate flags use `CLK_GATE_SET_TO_DISABLE`; wrong polarity would invert clock enable behavior.
- Registration failures are logged and skipped, but later consumers may still expect the missing clock by name.
- `kzalloc_obj(*cl)` allocations are cleaned by the custom unregister path; any mismatch between stored lookup count and registered clocks can leak or unregister the wrong object.

## Test/Build Signals
- Build signal is successful compilation with clock provider and clkdev APIs.
- Probe signal is absence of "Failed to register clk" messages and successful subsequent `devm_clk_get()` for audsys clocks.
- Runtime signal is DAPM clock supplies enabling/disabling the correct `AUDIO_TOP_CON*` gate bits.
