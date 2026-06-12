# Research: sources/linux/sound/soc/samsung/lowland.c

## Purpose
This machine driver supports Wolfson Lowland boards using WM5100, WM9081, Samsung I2S, and a WM1250 baseband link. It sets codec clocks, creates headset jack detection, and defines DAPM routes for speaker/headphone/line-out paths.

## Important APIs/data structures
Static DAI links cover CPU, baseband, and sub-speaker paths. `lowland_wm5100_init` configures WM5100 SYSCLK/OPCLK and starts jack detection. `lowland_wm9081_init` disables the sub LINEOUT pin and sets WM9081 MCLK. `lowland_codec_conf` gives the WM9081 a `Sub` prefix.

## Control flow
Probe assigns the card device and registers the card. During DAI initialization, the WM5100 link sets SYSCLK from MCLK1 and OPCLK output, creates a `Headset` jack, and calls `wm5100_detect`. The WM9081 link disables `LINEOUT` and configures its clock. Runtime audio follows fixed DAI formats and optional codec-to-codec parameters for the sub-speaker link.

## Dependencies
Dependencies include ASoC, DAPM, jack APIs, WM5100 and WM9081 codec APIs, Samsung I2S component names, and fixed board clocks derived from 44.1 kHz.

## Integration points
The platform driver name and alias are `lowland`. DAI links use hard-coded components `samsung-i2s.0`, `wm5100.1-001a`, `wm1250-ev1.1-0027`, and `wm9081.1-006c`.

## Risks
The driver is not DT-driven and depends on exact device names. Fixed 44.1 kHz-derived clocks and `sub_params` restrict the sub-speaker path. Static global jack/card data limits multi-instance safety.

## Test/build signals
Build requires `CONFIG_SND_SOC_LOWLAND`, Samsung I2S, WM5100, and WM9081. Runtime signals include card registration, successful WM5100/WM9081 init callbacks, headset detection, and working CPU/baseband/sub-speaker DAI paths.
