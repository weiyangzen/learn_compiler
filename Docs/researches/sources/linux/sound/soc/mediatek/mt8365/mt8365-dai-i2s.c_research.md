# Research: sources/linux/sound/soc/mediatek/mt8365/mt8365-dai-i2s.c

## Purpose
This file implements the MT8365 AFE I2S backend DAIs. It registers the primary `I2S` and `2ND I2S` CPU DAIs, programs the I2S register format/rate/word length fields, manages the associated audio clocks and APLL configuration, and handles the special 2nd-I2S ASRC path used when capture runs as clock slave.

## Important APIs and Data Structures
`struct mtk_afe_i2s_priv` describes each I2S instance: backend id, MCLK id, input/output clock ids, mux parent ids, clock multipliers, register offsets, config values, and whether the path is tied to ADDA. `mt8365_i2s_priv[]` supplies definitions for `MT8365_AFE_IO_I2S` and `MT8365_AFE_IO_2ND_I2S`.

Key APIs are `mt8365_dai_i2s_register()`, `mt8365_afe_set_i2s_out()`, `mt8365_afe_set_i2s_out_enable()`, `mt8365_dai_i2s_startup()`, `mt8365_dai_i2s_prepare()`, `mt8365_dai_i2s_shutdown()`, `mt8365_afe_2nd_i2s_hw_params()`, and `mt8365_afe_2nd_i2s_set_fmt()`. `get_iir_coef()` maps input/output sample-rate timing codes to coefficient tables used by the 2-channel ASRC.

## Control Flow
Registration allocates an `mtk_base_afe_dai`, appends it to `afe->sub_dais`, attaches two DAI drivers plus DAPM widgets/routes, and stores per-DAI private data through `mt8365_dai_set_priv()`.

Startup enables the main AFE clock, then enables the relevant input or output module clock unless the capture side is in external clock slave mode; slave capture instead enables the top clock gate for I2S input. Prepare skips already-prepared streams, computes the runtime rate and bit width, calls `mt8365_dai_set_config()` for output and/or input, enables APLL1 for 44.1 kHz-family rates or APLL2 for 8 kHz-family rates, reparents and sets the module clock to `rate * 256`, enables the I2S register bit, and records the prepared state.

For 2nd-I2S slave capture, prepare also configures the ASRC with a fixed 32 kHz input reference and the runtime output rate, writes optional IIR coefficients, programs frequency palettes and auto-reset thresholds, and enables the ASRC. Shutdown reverses prepared state, disables the I2S/ASRC path, drops the APLL association, disables clocks or top clock gates, and disables the main AFE clock.

## Dependencies
The file depends on Linux regmap and bitfield helpers, ALSA ASoC DAI/DAPM APIs, `sound/pcm_params.h`, and MT8365-local clock/common definitions from `mt8365-afe-clk.h` and `mt8365-afe-common.h`. It relies heavily on register and field macros from the MT8365 register header.

## Integration Points
Machine drivers bind to the DAI names `I2S` and `2ND I2S`. DAPM routes connect `I2S Playback` to `O03/O04`, `2ND I2S Playback` to `O00/O01`, and `2ND I2S Capture` to the input and FM mux. Other MT8365 DAI code can call `mt8365_afe_set_i2s_out()` or `mt8365_afe_set_i2s_out_enable()` for the ADDA-linked I2S output.

## Risks
The ASRC path hard-codes a 32 kHz input rate for slave capture, so platforms with a different external source need careful validation. `mt8365_afe_set_i2s_out_enable()` protects the ADDA-linked output refcount with a spinlock, but underflow is only clamped after decrement, so mismatched enable/disable callers could hide sequencing bugs. The DAI format setter for 2nd I2S stores inversion bits but only accepts I2S and left-justified formats; unsupported format combinations fail at runtime. Clock parent and rate changes assume APLL selection by `rate % 8000`.

## Test and Build Signals
Build coverage comes from compiling the MT8365 AFE driver with this DAI registered. Runtime signals include successful probe with both DAI names visible, playback and capture startup/prepare/shutdown without leaked prepared state, correct MCLK rates for 44.1 kHz and 48 kHz families, valid 16/24/32-bit playback on both DAIs, 2nd-I2S slave capture enabling ASRC, and DAPM routes powering the expected O/I endpoints.
