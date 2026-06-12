# Research: sources/linux/sound/soc/rockchip/rockchip_max98090.c

## Purpose
This file implements Rockchip machine-driver variants for boards with a MAX98090 analog codec, HDMI audio, or both.

## Important APIs/Data Structures
The file defines shared DAPM widget/route/control macros for MAX98090 and HDMI, jack state for headset and HDMI, three card templates (`rockchip_max98090_card`, `rockchip_hdmi_card`, and `rockchip_max98090_hdmi_card`), DAI-link arrays for analog, HDMI, and combined configurations, and an auxiliary TS3A227E headset detection device. `rk_aif1_hw_params()` programs CPU and codec MCLKs; `rk_aif1_startup()` constrains period size to 240 frames.

## Control Flow
Probe parses `rockchip,i2s-controller`, then chooses one of the three card templates based on whether `rockchip,audio-codec` and/or `rockchip,hdmi-codec` are present. It wires CPU/platform and codec OF nodes into the selected DAI links, parses TS3A227E headset codec when analog audio is present, parses the card name, and registers the card. Runtime init registers headset notifier handling or HDMI jack detection. Hardware params pick 12.288 MHz or 11.2896 MHz MCLK by sample-rate family and program the CPU DAI plus non-HDMI codec DAI.

## Dependencies
The driver depends on ASoC, OF platform devices, MAX98090, HDMI codec, TS3A227E headset switch, and Rockchip I2S. Kconfig selects the required codec/controller symbols.

## Integration Points
The platform driver matches `rockchip,rockchip-audio-max98090`. Device tree provides `rockchip,i2s-controller`, at least one of `rockchip,audio-codec` or `rockchip,hdmi-codec`, optional/required `rockchip,headset-codec` for analog configurations, and `rockchip,model`. DAPM routes connect MAX98090 pins and HDMI `TX` to user-visible endpoints.

## Risks
The static card/link templates are mutated during probe, which can complicate reprobe or multiple-card scenarios. Analog configurations require headset-codec parsing even if a board might not use TS3A227E. HDMI bypasses codec sysclk errors by link name comparison. The fixed 240-frame period constraint is a workaround for PL330 stress behavior and may surprise generic PCM clients.

## Test/Build Signals
Build requires `SND_SOC_ROCKCHIP_MAX98090` and selected codec dependencies. Runtime signals include correct card variant selection, headset and HDMI jack registration, valid MCLK programming for supported rates, and successful PCM startup with the 240-frame period constraint.
