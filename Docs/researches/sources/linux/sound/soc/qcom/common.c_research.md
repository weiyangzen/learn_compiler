# Research: sources/linux/sound/soc/qcom/common.c

## Purpose
This file provides shared Qualcomm ASoC machine-driver helpers for DT card/link parsing and jack setup. It builds DAI links from child nodes and supplies reusable headset and DisplayPort jack wiring.

## Important APIs/data structures
Exported APIs are `qcom_snd_parse_of()`, `qcom_snd_wcd_jack_setup()`, and `qcom_snd_dp_jack_setup()`. Default DAPM jack widgets include headphone, mic, and DP0-DP7 jacks. The parser allocates `snd_soc_dai_link` arrays and per-link CPU/platform components.

## Control flow
`qcom_snd_parse_of()` parses card name, widgets, routes, pin switches, aux devices, then iterates each available child link. For each link, it reads `link-name`, parses CPU DAI and ID, validates against `LPASS_MAX_PORT`, resolves optional platform phandle, parses codecs or creates a dummy codec for DPCM frontends, and marks DPCM links as nonatomic/ignore-suspend where appropriate. Jack setup helpers create card jacks, map button keys, and pass jack objects to codec components.

## Dependencies
The file depends on ASoC OF parsing helpers, Q6AFE DT binding IDs for LPASS port limits, sound jack APIs, input key codes, and `common.h`.

## Integration points
Multiple Qualcomm machine drivers call `qcom_snd_parse_of()` before applying platform-specific link ops. WCD and DP jack helpers are used by machine drivers with codec components that implement `set_jack`.

## Risks
The parser assumes CPU DAI phandle args include a valid first argument for link ID. Error paths manually put OF nodes and must stay balanced. Deprecated properties `qcom,model` and `qcom,audio-routing` are still accepted for compatibility.

## Test/build signals
Build should export the three helper symbols. Runtime tests should cover frontend and backend DT link shapes, optional platform nodes, default DAPM widgets when none are supplied, pin switches, aux devices, WCD headset buttons, and DP jack creation.
