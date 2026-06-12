# Research: sources/linux/sound/soc/codecs/adau17x1.c

## Purpose
Provides shared ASoC logic for ADAU1x61 and ADAU1x81 codecs: common controls, DAPM blocks, PLL/sysclk handling, TDM routing, DAI format setup, SigmaDSP firmware setup, register classification, resume, probe, and remove.

## Important APIs/Data Structures
Exports `adau17x1_dai_ops`, `adau17x1_probe()`, `adau17x1_remove()`, `adau17x1_add_widgets()`, `adau17x1_add_routes()`, register classification helpers, `adau17x1_resume()`, and `adau17x1_set_micbias_voltage()`. Uses `struct adau` from the header to store clocks, PLL bytes, type, DAI format, TDM slots, DSP bypass flags, regmap, and optional `sigmadsp`.

## Control Flow
Probe allocates state, optionally enables MCLK and precomputes PLL bytes, initializes SigmaDSP when firmware is available, and runs a bus mode switch. DAI ops validate clock source, program PLL, derive converter/DSP sampling divisors from PCM rate, set serial format, configure TDM slots and DSP bypass routes, and restrict startup params if SigmaDSP is present. DAPM events toggle PLL and apply ADC fixups. Firmware setup temporarily stops DSP, loads SigmaDSP, then restores state.

## Dependencies
Depends on Linux clk, regmap, ASoC, unaligned helpers, local `sigmadsp.h`, `adau-utils.h`, and `adau17x1.h`.

## Integration Points
Called by ADAU1761 and ADAU1781 core drivers and their bus wrappers. Exposes common DAI ops used by chip-specific DAI drivers.

## Risks
PLL and sample-rate divisors reject unsupported ratios. TDM masks must be paired and fit chip limits. DSP route controls update hardware routes based on cached TDM slots. Firmware absence is tolerated but changes topology behavior.

## Test/Build Signals
Build should link all exported symbols. Runtime validation includes successful MCLK prepare, PLL writes, DAPM PLL events, regcache sync on resume, TDM slot tests, and SigmaDSP safeload operations on DSP-capable chips.
