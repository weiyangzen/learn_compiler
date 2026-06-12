# Research: sources/linux/sound/soc/qcom/qdsp6/q6apm-lpass-dais.c

## Purpose
`q6apm-lpass-dais.c` implements AudioReach/Q6APM back-end LPASS DAI support. It binds the shared LPASS audio-port DAI table to APM graph operations, stores hardware-port media configuration, and opens/prepares/starts/stops BE graphs for HDMI/DP, I2S-like, and codec-DMA paths.

## Important APIs and Data Structures
`struct q6apm_lpass_dai_data` stores one `q6apm_graph *`, started flag, and `audioreach_module_config` per `APM_PORT_MAX` DAI ID. DAI op tables include `q6dma_ops`, `q6i2s_ops`, and `q6hdmi_ops`.

Important callbacks are `q6dma_set_channel_map()`, `q6hdmi_hw_params()`, `q6dma_hw_params()`, `q6apm_lpass_dai_startup()`, `q6apm_lpass_dai_prepare()`, `q6apm_lpass_dai_trigger()`, `q6apm_lpass_dai_shutdown()`, and `q6i2s_set_fmt()`.

## Control Flow
Probe allocates `q6apm_lpass_dai_data`, fills a `q6dsp_audio_port_dai_driver_config` with local ops, obtains the shared DAI table from `q6dsp_audio_ports_set_config()`, and registers the ASoC component.

Capture startup opens a graph early. Playback prepare opens the graph if it is not already open, matching the source-then-sink loading recommendation in the comment. Hardware params populate bit width, sample rate, channel count, channel map, DP index, and HDMI channel allocation. Prepare sends media format to the graph and prepares it. Trigger start/resume/pause-release starts the graph once. Shutdown stops the graph if started and closes it if allocated.

## Dependencies
The file depends on `q6dsp-lpass-ports.h` and the shared DAI table helper, `q6dsp-common.h` for HDMI channel allocation, `audioreach.h` for module config/channel mapping, and `q6apm.h` for graph lifecycle and media-format APIs.

## Integration Points
It registers for compatible `qcom,q6apm-lpass-dais` and exposes BE DAIs with `.be_pcm_base = 16`. Machine drivers reference these DAIs through DT phandles translated by `q6dsp_audio_ports_of_xlate_dai_name()`. These BE DAIs pair with FE streams from `q6apm-dai.c` through ASoC routing/topology.

## Risks
The per-port arrays are indexed by raw DAI ID, so all IDs used by the shared DAI table must be below `APM_PORT_MAX`. `q6dma_set_channel_map()` only handles selected codec DMA IDs; using it for other I2S IDs returns `-EINVAL`, so op assignment and machine-driver expectations must align. Start state is tracked locally and is not protected by a lock, relying on ASoC serialization.

## Test and Build Signals
Build signals include successful registration against the shared LPASS DAI table and correct availability of `q6dsp_audio_ports_set_config()`. Runtime validation includes BE DAI startup/prepare ordering, HDMI/DP channel allocation success, graph prepare/start/stop command success, and clean shutdown without leaked graph handles.
