# Research: sources/linux/sound/soc/mediatek/mt8188/mt8188-audsys-clkid.h

## Purpose
`mt8188-audsys-clkid.h` defines the local ids for MT8188 audsys gate clocks registered by `mt8188-audsys-clk.c`.

## Important APIs and Data Structures
- The single enum lists `CLK_AUD_*` ids for AFE core, LRCK counter, SPDIF/tuner clocks, APLL tuners, DAC/ADC and hi-res variants, DMIC gates, line-in/eARC tuners, I2S/TDM/HDMI paths, ASRCs, A1/A2/A3/A4 systems, PCMIF, all supported memif gates, GASRC gates, and `CLK_AUD_NR_CLK`.
- These ids index the `aud_clks[]` gate table in the implementation and the `lookup` array in `struct mt8188_afe_private`.

## Control Flow
The header does not execute logic. During audsys clock registration, the implementation uses this enum to size and index the gate table and lookup array. Later, the AFE clock layer maps selected audsys gates into its broader `MT8188_CLK_*` enum and clock-name table.

## Dependencies
There are no external include dependencies beyond standard C preprocessing. The enum order must stay aligned with the gate table in `mt8188-audsys-clk.c`.

## Integration Points
Used only by the audsys clock implementation among the listed files. Its ids indirectly feed `mt8188_afe_init_clock()` because registered names from this table become available through clkdev lookups.

## Risks
- Reordering ids without updating `aud_clks[]` changes which gate bit a name/id refers to.
- Some gate ids exist for clocks not pulled into the broader `MT8188_CLK_*` table, so not every audsys id is directly managed by higher-level DAI code.
- The enum starts `enum{` without a space, which is stylistic only but can stand out in kernel style review.

## Test and Build Signals
Compile-time array sizing catches some missing `CLK_AUD_NR_CLK` changes, but not semantic mismatches. Runtime probe, clock lookup success, and DAPM supply transitions are the useful validation signals.
