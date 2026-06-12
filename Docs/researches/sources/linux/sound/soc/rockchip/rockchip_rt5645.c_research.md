# Research: sources/linux/sound/soc/rockchip/rockchip_rt5645.c

## Purpose
This file implements a Rockchip ASoC machine driver for boards using an RT5645/RT5650 codec connected to a Rockchip I2S controller.

## Important APIs/Data Structures
The driver defines headset jack pins, DAPM widgets and routes for headphones, speakers, headset mic, and internal mic, pin-switch controls, one DAI link named `rt5645`, and one card template named `I2S-RT5650`. `rk_aif1_hw_params()` chooses codec/CPU MCLK by rate family. `rk_init()` creates headset/button jack reporting and calls `rt5645_set_jack_detect()`.

## Control Flow
Probe assigns the platform device to the card, parses `rockchip,audio-codec` and `rockchip,i2s-controller` phandles into the DAI link, uses the I2S node as the platform, parses `rockchip,model`, and registers the card. On errors or removal it releases OF node references. Runtime hardware params set CPU clock output and codec clock input for supported sample rates.

## Dependencies
The driver depends on ASoC card/jack APIs, Rockchip I2S, OF platform devices, and the RT5645 codec header/API. Kconfig requires I2C/GPIOLIB and selects `SND_SOC_RT5645`.

## Integration Points
The platform driver matches `rockchip,rockchip-audio-rt5645`. Device tree supplies `rockchip,audio-codec`, `rockchip,i2s-controller`, and `rockchip,model`. The DAI format makes the codec a clock/frame consumer using I2S normal polarity.

## Risks
MCLK selection rejects rates outside 8-96 kHz families listed in the switch. Static DAI/card structures are mutated with OF nodes and require cleanup on remove. Jack detection passes the same jack object for headphone, mic, and button reporting, so codec-side expectations must match.

## Test/Build Signals
Build requires `SND_SOC_ROCKCHIP_RT5645`. Runtime signals include successful phandle parsing, card registration, RT5645 jack setup, valid sysclk programming, and correct DAPM routing for headphone/speaker/mic endpoints.
