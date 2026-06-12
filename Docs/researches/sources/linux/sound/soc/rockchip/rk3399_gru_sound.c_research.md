# Research: sources/linux/sound/soc/rockchip/rk3399_gru_sound.c

## Purpose
This file implements the RK3399 GRU ASoC machine driver for boards combining DP/HDMI audio, DA7219 headset codec, DMIC, MAX98357A speaker amplifier, RT5514 capture codec, and optional RT5514 DSP wake-on-voice.

## Important APIs/Data Structures
The file defines a shared card `rockchip_sound_card`, DAPM widgets/controls, `rockchip_dais[]` templates, per-link DAPM route tables, `struct rockchip_sound_route`, and `struct dailink_match_data`. Hardware-parameter callbacks set MCLKs for MAX98357A, RT5514, DA7219, and DMIC links. Init callbacks configure DP jack reporting and DA7219 headset/button jack detection.

## Control Flow
Probe calls `rockchip_sound_of_parse_dais()`, reads optional `dmic-wakeup-delay-ms`, assigns the device, and registers the card. DT parsing clones the DAI-link template array, reads two `rockchip,cpu` phandles, iterates `rockchip,codec` phandles, matches each codec by compatible string and bus type, selects the proper CPU endpoint, fills codec/platform/cpu nodes, and appends matching DAPM routes. Startup constrains all handled streams to S16_LE and 8 kHz through 96 kHz. `hw_params` programs clocks and, for DMIC/RT5514 capture, sleeps for the configured wakeup delay.

## Dependencies
The driver depends on ASoC, I2C, SPI, input key definitions, DA7219 and RT5514 codec headers, generic DMIC and HDMI/DP codec components, and the Rockchip I2S controller. Codec matching uses OF compatible strings and bus lookups for RT5514 I2C versus SPI instances.

## Integration Points
The platform driver matches `rockchip,rk3399-gru-sound`. Device tree must supply ordered `rockchip,codec` phandles and `rockchip,cpu` phandles. DAI links map DP to the second CPU, RT5514 DSP directly to the SPI codec node, and other links to the first CPU. Jack state is surfaced through ALSA jack APIs and DAPM pins.

## Risks
The parser breaks at the first missing `rockchip,codec` index, so sparse codec lists can skip later devices. Global/static card and jack state can retain populated nodes across probe attempts. Bus-type matching for RT5514 depends on the device already existing on I2C/SPI. The startup callback overwrites runtime format capabilities to S16_LE for all links using these ops.

## Test/Build Signals
Build requires `SND_SOC_RK3399_GRU_SOUND` dependencies. Runtime validation should check all present codecs become DAI links, routes match the discovered links, DA7219 headset buttons map to input keys, DP jack registration succeeds, and MCLK values equal sample rate times 256 where expected.
