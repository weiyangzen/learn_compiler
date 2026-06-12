# Research: sources/linux/sound/soc/sunxi/sun8i-codec-analog.c

## Purpose
This file implements the analog-control ASoC component for Allwinner sun8i-era internal codecs. It models analog mixers, ADC/DAC endpoints, microphone amplifiers, headphone output, line input/output, microphone bias supplies, and SoC-specific feature sets.

## Important APIs and Data Structures
The register definitions cover ADDA analog registers such as headphone volume, mixer sources, DAC/PA source control, microphone gain, ADC mixer control, and bias enables. Controls are grouped as `snd_kcontrol_new` arrays, while widgets and routes are grouped as `snd_soc_dapm_widget` and `snd_soc_dapm_route` arrays.

`struct sun8i_codec_analog_quirks` selects optional blocks: headphone, HMIC bias, line in, line out, main mic bias, and MIC2. Helper functions such as `sun8i_codec_add_headphone()`, `sun8i_codec_add_linein()`, `sun8i_codec_add_lineout()`, `sun8i_codec_add_mic2()`, and `sun8i_codec_analog_add_mixer()` add feature-specific controls and routes.

## Control Flow
Probe maps the platform resource, creates the ADDA proxy regmap through `sun8i_adda_pr_regmap_init()`, and registers the component. Component probe obtains OF match quirks, adds the generic or V3s-specific mixer widgets, then conditionally adds headphone, HMIC, line input, line output, MBIAS, and MIC2 blocks.

The headphone DAPM event explicitly enables or disables the headphone amplifier and sleeps 700 ms on power-up for anti-pop settling. Most other helpers add controls, widgets, and routes in sequence and stop on the first registration error.

## Dependencies
The file depends on ASoC component and DAPM APIs, TLV control helpers, platform MMIO mapping, OF match data, regmap, and the ADDA proxy initializer from `sun8i-adda-pr-regmap.h`.

## Integration Points
It matches `allwinner,sun8i-a23-codec-analog`, `allwinner,sun8i-h3-codec-analog`, and `allwinner,sun8i-v3s-codec-analog`. It is separate from the digital codec component, and comments note that common analog ADC/DAC widgets must be manually linked to digital stream widgets at the card level because they live in separate DAPM contexts.

## Risks
Feature flags must match the SoC analog block; registering a route to a missing source creates unusable controls. The V3s mixer path has explicit special-case coverage and a TODO noting unsupported special cases. The headphone event blocks for 700 ms during power-up. Component probe calls `sun8i_codec_add_hmic()` twice in the HMIC branch, which may be accidental and could duplicate widget registration behavior depending on ASoC handling.

## Test and Build Signals
Build signals include successful compilation with the exported ADDA proxy regmap symbol. Runtime signals include analog component probe on each compatible, successful control/widget/route registration for the selected quirks, mixer paths appearing in DAPM, headphone anti-pop sequencing, and functional line, mic, and bias controls where advertised by device tree.
