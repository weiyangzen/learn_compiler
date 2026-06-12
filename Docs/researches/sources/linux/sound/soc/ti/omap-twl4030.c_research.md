# Research: sources/linux/sound/soc/ti/omap-twl4030.c

## Purpose
This machine driver supports TI OMAP boards using a TWL4030 codec. It replaces several older board-specific drivers by creating a two-link card for HiFi and optional voice paths, with DAPM widgets/routes and optional headset jack GPIO detection.

## Important APIs/Data Structures
`struct omap_twl4030` stores the headset jack object. `omap_twl4030_hw_params()` selects I2S format for stereo or DSP_A TDM format for four-channel streams. The card has two static DAI links: McBSP2 to `twl4030-hifi` and McBSP3 to `twl4030-voice`. DAPM widgets/routes cover headset, handsfree, earpiece, carkit, analog mics, digital mics, and line in.

## Control Flow
Probe accepts either DT or legacy platform data. DT mode parses `ti,model`, a required `ti,mcbsp` phandle, optional `ti,mcbsp-voice`, optional `ti,audio-routing`, and optional jack-detect GPIO property. Legacy mode uses platform card name and voice/custom routing flags. Link init creates GPIO-backed jack detection if the DT property is present, and disables unconnected pins for legacy custom routing.

## Dependencies
The file depends on ASoC card/DAPM/jack APIs, OF helpers, optional legacy `omap-twl4030` platform data, and `omap-mcbsp.h` for McBSP integration.

## Integration Points
It binds CPU/platform DAIs to McBSP by static names or DT phandles. It binds codec DAIs `twl4030-hifi` and `twl4030-voice`. Jack detection integrates with an optional GPIO named through `ti,jack-det-gpio`.

## Risks
The static global card and DAI links are mutated at probe time, so multi-instance use would be unsafe. DT parsing can reduce `card->num_links` to one when voice McBSP is missing. Four-channel operation depends on both CPU and codec accepting the runtime format switch.

## Test/Build Signals
Build requires TWL4030 codec DAI names, ASoC jack GPIO support, and McBSP symbols. Runtime signals include errors for missing card name/McBSP node, optional `fully_routed` when DT audio routing is present, and ALSA links for HiFi plus optionally Voice.
