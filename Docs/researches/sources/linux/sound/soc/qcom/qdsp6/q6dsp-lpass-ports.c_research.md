# Research: sources/linux/sound/soc/qcom/qdsp6/q6dsp-lpass-ports.c

## Purpose
`q6dsp-lpass-ports.c` provides a shared static table of LPASS audio-port ASoC DAI drivers. It centralizes DAI names, IDs, stream directions, rates, formats, and channel limits for USB, HDMI, DisplayPort, Slimbus, MI2S, LPI MI2S, TDM, and codec DMA ports, then lets transport-specific drivers attach their own DAI ops.

## Important APIs and Data Structures
The main data structure is the static `q6dsp_audio_fe_dais[]` array of `struct snd_soc_dai_driver`. Macros such as `Q6AFE_TDM_PB_DAI`, `Q6AFE_TDM_CAP_DAI`, `Q6AFE_CDC_DMA_RX_DAI`, `Q6AFE_CDC_DMA_TX_DAI`, `Q6AFE_DP_RX_DAI`, `Q6AFE_MI2S_RX_DAI`, and `Q6AFE_MI2S_TX_DAI` generate repetitive entries.

Exported APIs are `q6dsp_audio_ports_of_xlate_dai_name()` and `q6dsp_audio_ports_set_config()`. The latter accepts `struct q6dsp_audio_port_dai_driver_config` from the local header and assigns operation tables by DAI ID ranges.

## Control Flow
`q6dsp_audio_ports_of_xlate_dai_name()` scans the DAI table for a requested DT ID and returns the matching DAI name. `q6dsp_audio_ports_set_config()` iterates all entries and assigns `.ops` pointers based on ID families: HDMI/DP, Slimbus, MI2S/LPI MI2S, TDM, codec DMA, or USB. It returns the shared table and its size to the caller.

## Dependencies
The file depends on ALSA SoC/PCM headers, `qcom,q6afe.h` DT binding IDs, and `q6dsp-lpass-ports.h` for the ops config struct. It is transport-neutral and does not call AFE/APM/ASM directly.

## Integration Points
`q6apm-lpass-dais.c` uses this table to register AudioReach BE DAIs with APM-specific operations. Legacy AFE-based DAI drivers can use the same table with AFE-specific ops. Machine drivers and DT phandles use the IDs and names from this table to resolve DAIs.

## Risks
The table is global and mutable: `q6dsp_audio_ports_set_config()` overwrites `.ops` in place, so multiple components using the same table with different ops would conflict. ID range switches must track DT binding values exactly. Some visible table entries contain duplicated fields or format tokens, so compiler warnings and runtime DAI capabilities should be watched.

## Test and Build Signals
Build signals include successful compilation of the large DAI table and exported helpers. Runtime signals include correct DT DAI name translation, expected DAI capabilities in ALSA, and correct ops dispatch for HDMI/DP, DMA, MI2S, TDM, Slimbus, and USB families.
