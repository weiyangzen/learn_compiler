# Research: sources/linux/sound/soc/mediatek/mt8186/mt8186-dai-src.c

## Purpose
This file implements two MT8186 hardware sample-rate-converter DAIs. It registers SRC DAI drivers, DAPM routing, enable sequencing, rate bookkeeping, ASRC register programming, and IIR coefficient loading for downsampling cases.

## Important APIs/Data Structures
- `struct mtk_afe_src_priv` records downlink input rate and uplink output rate for each SRC.
- `mt8186_dai_src_register()` registers `HW_SRC_1` and `HW_SRC_2` and allocates private state for both with `mt8186_dai_set_priv()`.
- `mtk_get_src_freq_mode()` maps common sample rates to hardware frequency words.
- `get_iir_coeff()` selects a static coefficient table for supported downsampling rate pairs.
- `mtk_set_src_1_param()` and `mtk_set_src_2_param()` program the two ASRC register banks.

## Control Flow
`hw_params` records playback stream rates as `dl_rate` and capture stream rates as `ul_rate`, then writes the transformed rate into `GENERAL_ASRC_MODE`. DAPM route predicates allow `HW_SRC_*_Enable` only when both rates are nonzero. On pre-power-up, the enable event programs frequency modes, fixed ASRC tuning registers, clears the channel-set register, and optionally writes IIR coefficients into coefficient SRAM when input rate is higher than output rate. On post-power-up it turns on ASM and channel-set bits and clears start state. On pre-power-down it disables ASM and channel-set bits and clears the start-clear bit. `hw_free` resets the corresponding stored rate to zero.

## Dependencies
The file depends on regmap, `mt8186-afe-common.h` for DAI IDs/private storage/register fields/rate transform, and `mt8186-interconnection.h` for interconnect source bit IDs. It also relies on BIT/GENMASK-style field macros visible through included headers.

## Integration Points
The DAIs named `HW_SRC_1` and `HW_SRC_2` are referenced by backend links in `mt8186-mt6366.c`. DAPM routes connect SRC inputs to DL1, DL2, DL3, DL4, DL5, DL6, I2S0, and HW_GAIN2 outputs, and expose endpoints for SRC input/output integration. SRC output channels are also available as interconnect inputs for other DAIs such as I2S.

## Risks
Only listed rate pairs have IIR coefficient tables; unsupported downsampling pairs fail enable with `-EINVAL`. Upsampling disables IIR but still uses the same fixed ASRC setup values. The DAPM event logs dereference `src_priv` fields before null checks, assuming registration always initialized private state. Rate state is split across playback/capture streams, so route availability depends on both sides having configured `hw_params` before DAPM enable.

## Test/Build Signals
Build coverage should compile the coefficient arrays and ASRC register macros. Runtime signals include both SRC DAIs appearing, DAPM routes enabling only after both directions set rates, successful coefficient SRAM writes for supported downsampling pairs, and `hw_free` clearing route eligibility.
