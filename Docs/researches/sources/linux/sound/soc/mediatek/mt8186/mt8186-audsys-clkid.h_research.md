# Research: sources/linux/sound/soc/mediatek/mt8186/mt8186-audsys-clkid.h

## Purpose
Defines local numeric IDs for MT8186 audsys gate clocks registered from audio-top registers.

## Important APIs/Data Structures
- The enum lists gates from `CLK_AUD_AFE` through `CLK_AUD_ETDM_OUT1_BCLK`.
- IDs cover AFE core, 22M/24M APLL engines, APLL tuners, TDM, ADC/DAC, predistortion, TML, NLE, I2S BCLKs, ASRCs, high-resolution ADC/DAC paths, ADDA6, third DAC paths, and ETDM BCLKs.
- `CLK_AUD_NR_CLK` terminates the enum and sizes the audsys gate table and lookup storage.

## Control Flow
This file has no executable flow. It fixes the array indexes used by the audsys clock table in `mt8186-audsys-clk.c`.

## Dependencies
- Depends only on include guards and C enum ordering.
- Must remain synchronized with the gate descriptor array in the audsys clock implementation.
- Names are local driver IDs rather than dt-bindings IDs.

## Integration Points
- Used by `mt8186-audsys-clk.c` to index `aud_clks[]`.
- The registered clock names corresponding to these IDs are consumed by `mt8186-afe-clk.c` and DAPM clock supplies.
- `CLK_AUD_NR_CLK` is used for allocation and cleanup loops.

## Risks
- Reordering or inserting IDs without updating descriptor initializers can register gates under the wrong logical ID.
- If `CLK_AUD_NR_CLK` does not cover every descriptor, lookup storage and cleanup loops become inconsistent.
- Similar names such as APLL tuner and APLL2 tuner require careful mapping to the correct clock parent and bit.

## Test/Build Signals
- Build signal is successful array initialization indexed by every enum value.
- Static validation signal is `ARRAY_SIZE(aud_clks) == CLK_AUD_NR_CLK` in the implementation.
- Runtime signal is correct registration and cleanup of every expected audsys gate clock.
