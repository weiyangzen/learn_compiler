# Research: sources/linux/sound/soc/mediatek/mt8195/mt8195-audsys-clk.c

## Purpose
- Registers MT8195 audio-system clock gates used by ASoC DAPM clock supplies and other AFE code.
- Describes gate names, parent names, register offsets, bits, and gate polarity for AUD0, AUD1, AUD3, AUD4, AUD5, and AUD6 clock-control registers.

## Important APIs/Data Structures
- `struct afe_gate` stores one audio gate descriptor: ID, name, parent, register, bit, flags, and clock-gate flags.
- `GATE_AFE_FLAGS()`, `GATE_AFE()`, and `GATE_AUD*()` macros build gate descriptors tied to `AUDIO_TOP_CON*` registers.
- `aud_clks[CLK_AUD_NR_CLK]` is the complete clock-gate table for AFE core, LRCK counter, SPDIF tuners, APLL tuners, DAC/ADC, ADDA6 ADC, I2S/TDM/HDMI interfaces, PCMIF, ASRCs, MEMIFs, and GASRC blocks.
- `mt8195_audsys_clk_register()` is the exported registration entry point used by the MT8195 AFE clock initialization path.
- `mt8195_audsys_clk_unregister()` is installed as a devm action and unregisters gates plus clkdev lookup entries.

## Control Flow
- Registration allocates `afe_priv->lookup` with `CLK_AUD_NR_CLK` entries.
- For each `aud_clks[]` entry, it calls `clk_register_gate()` with `afe->base_addr + gate->reg`, the gate bit, `CLK_SET_RATE_PARENT`, and `CLK_GATE_SET_TO_DISABLE`.
- After a gate is registered, it allocates a `clk_lookup`, fills `con_id` with the gate name and `dev_id` with the AFE device name, and calls `clkdev_add()`.
- The clkdev lookup exists so DAPM `SND_SOC_DAPM_CLOCK_SUPPLY()` widgets can resolve clocks by the same string names used in DAI routes.
- On device-managed cleanup, unregister walks the lookup array, unregisters each gate clock, and drops the clkdev entry.

## Dependencies
- Uses Linux common clock framework APIs from `linux/clk.h`, `linux/clk-provider.h`, and `linux/clkdev.h`.
- Depends on MT8195 private AFE data from `mt8195-afe-common.h`, clock IDs from `mt8195-audsys-clkid.h`, and register offsets from `mt8195-reg.h`.
- Requires `afe->base_addr` to point at the audio MMIO register block before registration starts.

## Integration Points
- Called from the broader MT8195 AFE clock setup path, after `afe->platform_priv` and `afe->base_addr` exist.
- Provides clock names consumed by ADDA, ETDM, PCMIF, and MEMIF DAPM widgets such as `aud_dac`, `aud_adc`, `aud_pcmif`, `aud_tdm_in`, and `aud_memif_dl*`.
- The numeric IDs align with `mt8195-audsys-clkid.h` and with clock arrays in MT8195 private data.

## Risks
- `clk_register_gate()` failures are logged but do not abort registration, so later consumers may fail only when they request the missing clock.
- If `clk_lookup` allocation fails after some clocks were registered, the devm action has not yet been installed, so the caller receives `-ENOMEM` with already-registered gates from earlier iterations.
- Gate polarity uses `CLK_GATE_SET_TO_DISABLE`; incorrect register semantics would invert clock enable behavior.
- Clock parent names must match top-level clock-provider names exactly, or rate propagation and enable sequencing can fail.
- The table is indexed by `CLK_AUD_NR_CLK`; missing, reordered, or duplicate enum entries can misalign private lookup storage with registered gates.

## Test/Build Signals
- Build success requires all clock IDs and `AUDIO_TOP_CON*` registers to be defined by the included MT8195 headers.
- Runtime validation is visible through successful DAPM activation of clock supplies and no `Failed to register clk` messages during AFE probe.
- Audio paths using every gate family should be smoke-tested: ADDA, PCMIF, ETDM/I2S/TDM/HDMI, MEMIF, and GASRC.
