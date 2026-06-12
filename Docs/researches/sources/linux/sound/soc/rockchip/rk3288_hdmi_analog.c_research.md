# Research: sources/linux/sound/soc/rockchip/rk3288_hdmi_analog.c

## Purpose
This file is a Rockchip RK3288 ASoC machine driver for boards with one analog codec and HDMI audio on a shared I2S controller.

## Important APIs/Data Structures
`struct rk_drvdata` stores the optional headphone amplifier enable GPIO. The card uses DAPM widgets for `Analog` and `HDMI`, pin-switch controls, one DAI link named `Codecs`, and a headphone jack with optional GPIO detection. `rk_hw_params()` selects master-clock rates based on PCM sample rate and programs both CPU and analog codec DAIs.

## Control Flow
Probe allocates machine state, gets optional `rockchip,hp-en` GPIO, parses `rockchip,model`, resolves the analog codec phandle and codec DAI name, resolves `rockchip,i2s-controller`, uses that node as platform, parses `rockchip,routing`, stores drvdata, and registers the card. Link init optionally enables headphone jack detection when `rockchip,hp-det-gpios` is present. DAPM power events toggle the headphone enable GPIO.

## Dependencies
The driver depends on platform-device, GPIO descriptor, ASoC card/DAI/DAPM/jack APIs, the Rockchip I2S register header, an analog codec referenced by DT, and an HDMI codec named `hdmi-audio-codec.2.auto` with DAI `i2s-hifi`.

## Integration Points
The platform driver matches `rockchip,rk3288-hdmi-analog`. Device tree must provide `rockchip,audio-codec`, `rockchip,i2s-controller`, `rockchip,model`, and optional routing/headphone GPIO properties. The DAI format sets codecs as clock/frame consumers using I2S normal bit/frame polarity.

## Risks
The HDMI codec component is partly hard-coded while the analog codec is DT-resolved, so platform naming changes can break HDMI binding. MCLK selection rejects rates outside the enumerated families. Optional jack GPIO setup does not check return values from jack creation/addition. GPIO naming and polarity must match board wiring.

## Test/Build Signals
Build requires `SND_SOC_RK3288_HDMI_ANALOG` and selected codec/controller dependencies. Runtime signals include successful card-name/routing parsing, both codec components binding, headphone GPIO toggling via DAPM, and valid sysclk programming for supported rates.
