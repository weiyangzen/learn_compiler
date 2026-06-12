# Research: sources/linux/sound/soc/fsl/imx-es8328.c

## Purpose
`imx-es8328.c` is an i.MX machine driver for ES8328 codec boards. It programs AUDMUX routing, binds an SSI controller to the ES8328 codec DAI, registers DAPM widgets/controls, and optionally enables headset jack GPIO detection.

## Important APIs/Data Structures
- `struct imx_es8328_data` owns the card, DAI link, optional jack GPIO, and small name buffers.
- `imx_es8328_dai_init()` creates a headset jack and attaches the optional GPIO descriptor.
- DAPM widgets include `"Mic Jack"`, `"Headphone"`, `"Speaker"`, and regulator supply `"audio-amp"`.
- `imx_es8328_probe()` handles DT parsing, AUDMUX setup, DAI-link creation, routing parsing, and card registration.

## Control Flow
Probe reads `mux-int-port` and `mux-ext-port`, validates one-based port numbers, converts them to zero-based ports, and configures the internal and external AUDMUX ports. It then parses `ssi-controller` and `audio-codec`, resolves the SSI platform device, allocates data and two link components, optionally gets a `"jack"` GPIO, and builds a single I2S DAI link with codec DAI `"es8328-hifi-analog"` and CPU/provider clock format. Card name and routing are parsed from `model` and `audio-routing`, then the card is registered. At runtime, DAI init registers jack pins if the GPIO exists.

## Dependencies
- Depends on `imx-audmux.h`, GPIO descriptors, OF phandles, ASoC jack support, and the ES8328 codec driver.
- Requires DT compatible `"fsl,imx-audio-es8328"`.

## Integration Points
- Integrates an i.MX SSI DAI with an ES8328 codec over I2S.
- Uses AUDMUX exported helpers for physical signal routing.
- Exposes DAPM pin switches for headphone and mic jack.

## Risks
- AUDMUX setup occurs before phandle validation; an invalid later phandle can leave hardware routing modified.
- `headset_jack` and related arrays are static, so multiple cards would share jack state.
- The driver rejects `mux-*` port `0` and ports above seven, assuming hardware routing matches that range.

## Test/Build Signals
- Build requires AUDMUX exports, ES8328 codec support, and ASoC jack/GPIO support.
- Runtime signals include registered card name from `model`, working jack GPIO reports, and successful I2S playback/capture.
- DT tests should cover missing mux ports, invalid phandles, optional jack GPIO absence, and bad routing strings.
