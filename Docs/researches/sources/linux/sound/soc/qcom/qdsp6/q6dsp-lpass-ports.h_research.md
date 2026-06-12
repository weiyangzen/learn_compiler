# Research: sources/linux/sound/soc/qcom/qdsp6/q6dsp-lpass-ports.h

## Purpose

`q6dsp-lpass-ports.h` declares the common DAI-port configuration interface used by Qualcomm QDSP6 LPASS audio-port components. It lets a concrete backend driver provide per-port DAI operations while sharing the generated DAI-driver table and device-tree DAI name translation logic.

## Important APIs/Data Structures

- `struct q6dsp_audio_port_dai_driver_config` carries optional DAI `probe`/`remove` callbacks plus operation tables for HDMI, SLIMbus, I2S, TDM, DMA, and USB DAI classes.
- `q6dsp_audio_ports_set_config()` returns a configured `struct snd_soc_dai_driver` array and reports the number of DAIs.
- `q6dsp_audio_ports_of_xlate_dai_name()` maps an OF phandle argument to an ASoC DAI name.

## Control Flow

This header has no runtime control flow. Drivers include it, build a configuration structure, and call the shared helper during component registration.

## Dependencies

It depends on ASoC types such as `struct snd_soc_dai_driver`, `struct snd_soc_dai_ops`, `struct snd_soc_component`, and OF phandle argument handling.

## Integration Points

The declarations integrate Q6 AFE/APM-style LPASS port drivers with machine-driver DAI links that reference CPU DAIs from device tree.

## Risks

The config object is operation-table based, so a missing member can silently leave a whole DAI class without callbacks. The OF translator must stay synchronized with the generated DAI IDs and names.

## Test/Build Signals

Build coverage comes from QDSP6 LPASS port drivers including this header. Runtime signals are successful ASoC card registration and DAI-link resolution for HDMI, SLIMbus, I2S, TDM, DMA, or USB backends.
