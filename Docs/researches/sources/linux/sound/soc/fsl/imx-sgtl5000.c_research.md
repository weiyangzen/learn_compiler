# Research: sources/linux/sound/soc/fsl/imx-sgtl5000.c

## Purpose
`imx-sgtl5000.c` is an i.MX machine driver for SGTL5000 codec boards. It programs AUDMUX routing, binds an SSI controller to the SGTL5000 codec, parses card routing/name, and sets the codec sysclk from its clock.

## Important APIs/Data Structures
- `struct imx_sgtl5000_data` owns the DAI link, card, codec clock, and clock frequency.
- `imx_sgtl5000_dai_init()` calls `snd_soc_dai_set_sysclk()` with `SGTL5000_SYSCLK`.
- DAPM widgets model mic, line-in, headphone, line-out, and external speaker endpoints.
- Probe reads mux ports, SSI and codec phandles, codec clock, and builds one I2S DAI link.

## Control Flow
Probe reads one-based `mux-int-port` and `mux-ext-port`, converts them to zero-based values, configures internal/external AUDMUX ports, resolves `ssi-controller` and `audio-codec`, finds both devices, obtains the codec clock, and stores its rate. It builds a single link with codec DAI `"sgtl5000"` and CPU/platform of-node set to the SSI node, parses `model` and `audio-routing`, registers the card, and releases references. Remove releases the codec clock.

## Dependencies
- Depends on `imx-audmux.h`, the SGTL5000 codec header, OF/I2C helpers, clocks, and ASoC core.
- Requires compatible `"fsl,imx-audio-sgtl5000"`.

## Integration Points
- Integrates SSI, AUDMUX, SGTL5000 codec, and board DAPM routing.
- Uses `snd_soc_pm_ops` for card-level power management.

## Risks
- AUDMUX is configured before later probe deferrals, so failed codec/SSI probe can leave routes programmed.
- `clk_get()`/`clk_put()` are manual instead of devm-managed; all error paths must preserve `data` state correctly.
- Only one codec DAI name and I2S clock format are supported.

## Test/Build Signals
- Build requires SGTL5000 codec support and AUDMUX exports.
- Runtime signals include card registration, correct codec sysclk rate, and working playback/capture.
- Tests should cover missing phandles, deferred SSI/codec probe, missing codec clock, and remove cleanup.
