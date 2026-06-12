# Research: sources/linux/sound/soc/qcom/apq8016_sbc.c

## Purpose
This file implements APQ8016 SBC/MSM8916 machine-card support. It parses Qualcomm sound-card DT, configures MI2S IOMUX registers, sets up headset jack reporting, applies backend ops for LPASS or QDSP6 paths, and registers the ASoC card.

## Important APIs/data structures
`struct apq8016_sbc_data` embeds the card, IOMUX bases, jack state, and MI2S clock reference counts. `apq8016_dai_init()` configures MI2S-specific IOMUX bits and codec MCLK/jack callbacks. QDSP6 helpers map Q6AFE DAI IDs to LPASS MI2S IDs, set bit clocks, and apply fixed backend params of 48 kHz, 2 channels, S16_LE.

## Control flow
Probe obtains a match-data `add_ops` callback, allocates card private data, installs DAPM widgets/controls, calls `qcom_snd_parse_of()`, maps `mic-iomux` and `spkr-iomux`, stores private data, applies LPASS or QDSP6 link ops, and registers the card. During link init, IOMUX bits are written and the shared headset jack is created once. QDSP6 startup/shutdown reference-counts MI2S bit-clock enable per port.

## Dependencies
Dependencies include ASoC, jack/input key APIs, MMIO, clocks, DT binding IDs for APQ8016 LPASS and Q6AFE, `common.h`, and QDSP6 AFE definitions.

## Integration points
OF compatibles are `qcom,apq8016-sbc-sndcard` and `qcom,msm8916-qdsp6-sndcard`. The file uses `qcom_snd_parse_of()` for link creation and configures codec components through `snd_soc_component_set_sysclk()` and `snd_soc_component_set_jack()`.

## Risks
IOMUX writes are direct read-modify-write without locking. QDSP6 clock reference counts must stay balanced across startup/shutdown. `qdsp6_dai_get_lpass_id()` returns `-EINVAL` for unexpected CPU DAI IDs, which can fail init or clock setup. Jack setup is shared and assumes all codecs tolerate the same jack object or return `-ENOTSUPP`.

## Test/build signals
Build requires APQ8016 LPASS or QDSP6/common helper selections. Runtime tests should verify card DT parsing, IOMUX mappings by MI2S port, headset key events, fixed BE params on QDSP6 links, and bit-clock enable/disable reference counting.
