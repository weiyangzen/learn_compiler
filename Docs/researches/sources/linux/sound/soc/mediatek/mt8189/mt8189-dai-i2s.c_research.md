# Research: sources/linux/sound/soc/mediatek/mt8189/mt8189-dai-i2s.c

## Purpose

`mt8189-dai-i2s.c` implements MT8189 ETDM-backed I2S input and output DAIs. It registers I2S capture DAIs `I2SIN0` and `I2SIN1`, playback DAIs `I2SOUT0`, `I2SOUT1`, and eight-channel `I2SOUT4`, exposes loopback and dummy-routing controls, manages APLL/MCLK supplies, configures ETDM registers from PCM params, and supports optional shared-I2S relationships from device tree properties.

## Important APIs/Data Structures

- `struct mtk_afe_i2s_priv` stores DAI ID, active sample rate, share property/name mapping, share DAI ID, MCLK ID/rate/APLL, channel count, sync, mode, slave mode, and loopback fields.
- `get_etdm_wlen()`, `get_etdm_lrck_width()`, `get_etdm_rate()`, and `get_etdm_inconn_rate()` translate PCM format/rate into ETDM register encodings.
- `mtk_dai_i2s_controls[]` exposes loopback controls for `I2SIN0` and `I2SIN1`.
- `mtk_dai_i2s_widgets[]` defines I2S output mixers, ETDM enable supplies, MCLK supplies, clock-gate supplies, APLL supplies, dummy input/output widgets, and muxes.
- Conditional DAPM route callbacks `mtk_afe_i2s_share_connect()`, `mtk_afe_i2s_apll_connect()`, `mtk_afe_i2s_mclk_connect()`, and `mtk_afe_mclk_apll_connect()` decide routes based on private state.
- `mtk_dai_i2s_driver[]` registers five DAIs and binds them to `mtk_dai_i2s_ops`.
- `mt8189_i2s_priv[]` is the static template for per-DAI private data and default share relations.

## Control Flow

`mt8189_dai_i2s_register()` allocates a sub-DAI container, attaches the I2S DAI drivers, controls, widgets, and routes, initializes private data from `mt8189_i2s_priv[]`, parses optional share properties from the AFE device tree node, and appends the sub-DAI to `afe->sub_dais`.

When a stream reaches `hw_params`, `mtk_dai_i2s_hw_params()` calls `mtk_dai_i2s_config()` for the current DAI ID. The config function validates private data, records the rate, then writes different ETDM input or output registers depending on the DAI. For inputs, it configures initial count/point, LRCK reset, APLL clock source, auto clock enable, sample-rate timing, relatch timing, AFIFO behavior, output-to-latch timing, I2S format, relatch domain, bit length, word length, and cowork master selection. For outputs, it configures analogous ETDM output registers and cowork selection for OUT0/OUT1. If the DAI has a valid shared I2S target, it recursively configures that shared DAI with the same params.

`set_sysclk` validates output-clock direction, derives the APLL from the requested frequency, ensures the APLL rate is divisible by the requested MCLK, stores `mclk_rate` and `mclk_apll`, and mirrors those settings into a share target when present. DAPM MCLK supplies later call `mt8189_mck_enable()` and `mt8189_mck_disable()` based on those stored rates. APLL DAPM supplies enable/disable APLL1 or APLL2 depending on widget name.

## Dependencies

This file uses Linux bitops/regmap, ALSA PCM params, ASoC DAPM/control APIs, `mt8189-afe-clk.h`, `mt8189-afe-common.h`, `mt8189-interconnection.h`, and `../common/mtk-afe-fe-dai.h`. It depends on clock helpers such as `mt8189_get_apll_by_rate()`, `mt8189_get_apll_rate()`, `mt8189_get_apll_by_name()`, `mt8189_apll1_enable()`, `mt8189_apll2_enable()`, and `mt8189_mck_enable()`.

## Integration Points

The file exports `mt8189_dai_i2s_register()` to the PCM platform probe. Machine-driver backend links reference `I2SIN0`, `I2SIN1`, `I2SOUT0`, and `I2SOUT1`; `I2SOUT4` is registered for routing even though this machine-driver subset does not define a dedicated BE link for it. Output mixers consume FE memifs and internal sources using interconnection IDs from `mt8189-interconnection.h`. Device-tree properties named `i2sin0-share`, `i2sin1-share`, `i2sout0-share`, `i2sout1-share`, and `i2sout4-share` can override share behavior.

## Risks

- `get_etdm_rate()` and `get_etdm_inconn_rate()` return zero for unsupported rates instead of reporting an error; zero is also a valid-looking selector for 8 kHz in some mappings.
- Shared-DAI configuration is recursive. Misconfigured share properties that form cycles could recurse indefinitely.
- `mtk_dai_i2s_set_sysclk()` uses `if (i2s_priv->share_i2s_id > 0)` rather than `>= 0`, so sharing to DAI ID zero would not mirror MCLK state.
- Widget-name parsing in `get_i2s_id_by_name()` uses string prefixes and is sensitive to naming conventions for MCLK widgets and DAI widgets.
- MCLK DAPM power-up does not check the return value from `mt8189_mck_enable()`, so clock enable failures may not abort the route.
- Manual mixer/interconnection definitions for I2SOUT channels can create silent channel swaps if bit offsets are wrong.

## Test/Build Signals

Build signals include successful compilation of the exported `mt8189_dai_i2s_register()` and clock helper references. Runtime validation should exercise 48 kHz and non-48 kHz rates, `set_sysclk` divisibility checks, APLL1/APLL2 selection, MCLK enable/disable DAPM events, I2SIN loopback controls, dummy-widget routes, and device-tree share properties. Useful audio tests are capture on `I2SIN0`/`I2SIN1`, playback on `I2SOUT0`/`I2SOUT1`, and multi-channel playback on `I2SOUT4` if exposed by the board.
