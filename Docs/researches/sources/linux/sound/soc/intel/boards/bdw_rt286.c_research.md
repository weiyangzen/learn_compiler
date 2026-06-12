# Research: sources/linux/sound/soc/intel/boards/bdw_rt286.c

## Purpose
This machine driver supports Broadwell Wildcat Point systems with the Realtek RT286 codec. It wires Haswell/Broadwell DSP front ends to an SSP0 I2S codec back end and exposes standard speaker, headphone, mic, DMIC, and line widgets.

## Important APIs/Data Structures
- `card_headset` and `card_headset_pins` represent headset jack state.
- `card_dai_links` defines four FE links (`System PCM`, `Offload0`, `Offload1`, `Loopback PCM`) and one BE codec link.
- `bdw_rt286_card` provides suspend/resume hooks and the ASoC card topology.

## Control Flow
`bdw_rt286_probe()` obtains ACPI machine data, fixes platform names, sets legacy or SOF card naming, and registers the card. `codec_link_init()` creates a combined headset jack and calls `snd_soc_component_set_jack()`. `codec_link_exit()`, `card_suspend_pre()`, and `card_resume_post()` detach and reattach jack detection around card lifetime and suspend/resume. BE `hw_params_fixup` forces 48 kHz stereo S16_LE and `codec_link_hw_params()` selects the RT286 PLL clock path.

## Dependencies
The file depends on ASoC core, Broadwell/Haswell platform component `haswell-pcm-audio`, RT286 codec APIs, ACPI machine data, and jack support.

## Integration Points
The codec is hardcoded as `i2c-INT343A:00` with DAI `rt286-aif1`. The platform driver name and alias are `bdw_rt286`; Kconfig builds it through `SND_SOC_INTEL_BROADWELL_MACH`.

## Risks
The FE/BE names must match firmware topology expectations. Jack reattachment depends on finding codec DAI `rt286-aif1`; a codec-name mismatch would leave jack detection disabled after resume.

## Test/Build Signals
Build should validate RT286 symbols and the DPCM DAI-link macros. Runtime signals include successful creation of all FE PCMs, correct 48 kHz stereo BE negotiation, and headset jack events before and after suspend/resume.
