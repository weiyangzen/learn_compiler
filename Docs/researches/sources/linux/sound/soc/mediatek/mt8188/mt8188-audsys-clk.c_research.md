# Research: sources/linux/sound/soc/mediatek/mt8188/mt8188-audsys-clk.c

## Purpose
`mt8188-audsys-clk.c` creates software-visible clock gates for the MT8188 audio subsystem registers. It registers gate clocks backed by `AUDIO_TOP_CON*` bits so the ASoC component can obtain them through `devm_clk_get()` and DAPM clock supplies.

## Important APIs and Data Structures
- `struct afe_gate` describes a gate id, name, parent name, register offset, bit, gate flags, and common-clock flags.
- `GATE_AFE*` macros build gate entries for `AUDIO_TOP_CON0`, `CON1`, `CON3`, `CON4`, `CON5`, and `CON6`.
- `aud_clks[CLK_AUD_NR_CLK]` maps `CLK_AUD_*` ids to gate definitions, covering AFE core, APLL tuners, DAC/ADC, DMIC, I2S/TDM/HDMI, ASRC, A1/A2 systems, PCMIF, memifs, and GASRC clocks.
- `mt8188_audsys_clk_register()` registers each gate with `clk_register_gate()`, creates a `clk_lookup`, stores it in `mt8188_afe_private::lookup`, and attaches cleanup through `devm_add_action_or_reset()`.
- `mt8188_audsys_clk_unregister()` unregisters each gate and drops the lookup.

## Control Flow
Clock registration is called during AFE clock initialization. It allocates the lookup array, iterates the static gate table, registers each gate at `afe->base_addr + gate->reg`, creates a lookup keyed by gate name and device name, and stores it for later cleanup. Cleanup walks the lookup array, unregisters the gate clock, and drops the clkdev lookup.

## Dependencies
This file depends on Linux common clock provider APIs, clkdev lookup APIs, `mt8188-afe-common.h` for private driver state, `mt8188-audsys-clkid.h` for gate ids, and `mt8188-reg.h` for `AUDIO_TOP_CON*` offsets. It assumes `afe->base_addr` has already been mapped before registration.

## Integration Points
`mt8188_afe_init_clock()` calls `mt8188_audsys_clk_register()` before resolving named clocks. DAI DAPM widgets use `SND_SOC_DAPM_CLOCK_SUPPLY()` names such as `aud_dac`, `aud_adc`, `aud_pcmif`, and `aud_hdmi_out`, which depend on these lookup registrations.

## Risks
- Failed `clk_register_gate()` logs an error but continues, so probe may fail later at `devm_clk_get()` or audio paths may miss specific gates.
- If allocation of a `clk_lookup` fails after some gates are registered, cleanup relies on devm action state and may leave partially registered clocks until device cleanup.
- Gate names and parent names must match the clock tree names used by the platform; mismatches break parent propagation or DAPM supplies.

## Test and Build Signals
Compile coverage requires common clock provider support. Probe logs signal gate registration failures. Runtime validation should inspect that `devm_clk_get()` in `mt8188_afe_init_clock()` succeeds for audsys gate names and that DAPM power transitions can enable supplies for ADDA, DMIC, PCMIF, eTDM, and memif gates.
