# Research: sources/linux/sound/soc/mediatek/mt8188/mt8188-dai-etdm.c

## Purpose
`mt8188-dai-etdm.c` implements MT8188 eTDM, HDMI, and DisplayPort audio DAI support. It configures eTDM input/output register sets, MCLK parent/rate selection, APLL DAPM dependencies, multi-pin and one-pin channel layout, master/slave and cowork sync modes, HDMI/DPTX routing muxes, and device-tree properties for eTDM behavior.

## Important APIs and Data Structures
- `struct etdm_con_reg` groups the six register offsets for an eTDM endpoint.
- `struct mtk_dai_etdm_rate` maps sample rates to eTDM FS timing values.
- `struct mtk_dai_etdm_priv` caches data mode, slave mode, clock inversion, rate, format, TDM slots/LRCK width, MCLK frequency/APLL/direction, cowork source/slave ids, and disabled input channels.
- Helper maps such as `get_etdm_reg()`, `get_etdm_dir()`, `mtk_dai_etdm_get_cg_id_by_dai_id()`, `mtk_dai_etdm_get_clk_id_by_dai_id()`, and `mtk_dai_etdm_get_clkdiv_id_by_dai_id()` translate DAI ids to registers and clocks.
- DAPM event handlers control APLL supplies, endpoint MCLK, DPTX MCLK, and eTDM clock gates.
- `mtk_dai_etdm_configure()` writes shared format, bit length, word length, channel count, and slave-mode fields, then delegates to input or output endpoint configuration.
- `mtk_dai_etdm_hw_params()` handles normal and cowork modes, configuring master and slave endpoints consistently.
- `mtk_dai_etdm_set_fmt()`, `mtk_dai_etdm_set_sysclk()`, and `mtk_dai_etdm_set_tdm_slot()` cache machine-driver format, clock, and slot decisions.
- `mtk_dai_hdmitx_dptx_hw_params()` adds DPTX channel/word-length setup and uses eTDM OUT3-style configuration.
- `mt8188_dai_etdm_register()` registers six DAIs: `DPTX`, `ETDM1_IN`, `ETDM2_IN`, `ETDM1_OUT`, `ETDM2_OUT`, and `ETDM3_OUT`.

## Control Flow
Registration installs static DAI, control, widget, and route tables, allocates private state for all eTDM endpoints, aliases `DPTX` private data to `ETDM3_OUT`, parses device-tree properties, and builds cowork slave lists. Machine-driver callbacks set format, MCLK, and TDM slot state before streams run. At hw_params, the driver selects effective channels from slots when present, validates BCLK against `MT8188_ETDM_NORMAL_MAX_BCK_RATE`, writes common `CON0` fields, configures input AFIFO/LRCK/update-gap/disable-channel registers or output relatch/LRCK/FS registers, and applies cowork sync for slave endpoints.

DAPM routes then turn endpoint supplies on only when their conditional connect callbacks match cached state. APLL routes choose APLL1 for 8 kHz-family rates and APLL2 for 44.1 kHz-family rates. MCLK routes choose the endpoint whose `mclk_freq` is nonzero, including cowork-source MCLK sharing. Clock-gate and enable supplies power the relevant eTDM registers; HDMI/DPTX mux routes select audio channels from `DL10`.

## Dependencies
This file depends on regmap, bitfield helpers, runtime PM, ALSA PCM params and DAI format/sysclk/slot callbacks, MT8188 clock helpers, shared AFE ids/private state, and MT8188 register definitions. It consumes device-tree properties from `afe->dev->of_node`: `mediatek,<etdm>-multi-pin-mode`, `mediatek,<etdm>-cowork-source`, and `mediatek,<etdm>-chn-disabled`.

## Integration Points
The platform driver calls `mt8188_dai_etdm_register()` through the DAI callback table. It uses APLL helpers from `mt8188-afe-clk.c`, audsys gates from `mt8188-audsys-clk.c`, and shared ids from `mt8188-afe-common.h`. Routes connect eTDM capture endpoints to `UL8` and `UL3`, HDMI/DPTX playback to `DL10`, and expose `ETDM_INPUT`/`ETDM_OUTPUT` to machine drivers. The AFE platform file special-cases memif and IRQ timing for eTDM-related memifs.

## Risks
- DAI id/name parsing uses string prefixes in DAPM connect callbacks; route-name drift can break conditional supplies.
- `mtk_dai_etdm_enable_mclk()` enables the mux clock before setting the parent and does not unwind if `clk_set_parent()` or divider rate setup fails.
- DPTX and `ETDM3_OUT` share private state, so concurrent or conflicting HDMI/DPTX use needs careful routing.
- Cowork mode depends on valid device-tree source indexes and does not prevent every problematic graph, only logging if a selected master also has a source.
- eTDM OUT1 explicitly rejects slave mode; machine drivers must avoid advertising unsupported formats for that DAI.
- BCLK validation rejects configurations over 24.576 MHz, which can constrain high-rate/high-channel/high-width TDM layouts.

## Test and Build Signals
Build validation requires all eTDM/DPTX register macros and ASoC DAI operation support. Runtime testing should cover all five eTDM endpoints plus DPTX, master and slave format settings, one-pin versus multi-pin mode, TDM slot overrides, MCLK enable/disable with both APLL families, cowork source properties, disabled input channels, 8 kHz-family and 44.1 kHz-family rates, and HDMI/DPTX channel mux routing from `DL10`. Useful diagnostics include `bck rate not support`, invalid device-tree id/channel logs, MCLK/APLL route activation, and DAPM supply transitions for endpoint CG/EN/MCLK widgets.
