# Research: sources/linux/include/sound/soc.h

## Purpose
This is the umbrella ASoC core header. It defines control-construction macros, card/component registration APIs, runtime and DAI-link data structures, PCM/compress operations, control handlers, device-tree helpers, AC97 integration, runtime utilities, and lock helpers that tie the split ASoC headers together.

## Important APIs and Data Structures
The file provides many `SOC_*` and `SND_SOC_BYTES*` macros that build ALSA mixer, enum, byte, TLV, strobe, and external controls around `soc_mixer_control`, `soc_enum`, `soc_bytes`, and `soc_bytes_ext`. Registration APIs include card and component registration, component lookup, PCM/compress creation, AC97 allocation/ops, control addition, runtime lookup/action, hardware capability calculation, DAI format setup, and device-tree DAI/link parsing. Major structures include `snd_soc_pcm_stream`, `snd_soc_ops`, `snd_soc_compr_ops`, `snd_soc_dai_link_component`, `snd_soc_dai_link`, `snd_soc_codec_conf`, `snd_soc_aux_dev`, `snd_soc_card`, `snd_soc_pcm_runtime`, mixer/bytes/mreg/enum controls, and inline helpers for DAI link arrays, runtime DAIs, card iteration, mutex locking, and platform-name fixup.

## Control Flow
Machine drivers describe cards with DAI links, codec configs, auxiliary devices, controls, widgets, routes, and callbacks. Components register with optional DAIs. Card registration binds components, creates runtimes for links, creates PCM or compressed devices, adds controls and DAPM objects, and runs probe callbacks. During stream operation the core coordinates link, component, and DAI callbacks, runtime activation counts, DAPM, DPCM, and control state.

## Dependencies
The header depends on Linux device, platform, regmap, mutex, notifier, OF, workqueue, interrupt, and PM infrastructure plus ALSA core, PCM, control, compressed audio, and AC97 headers. It includes `soc-dapm.h`, `soc-dpcm.h`, `soc-topology.h`, `soc-dai.h`, `soc-component.h`, `soc-card.h`, and `soc-jack.h`.

## Integration Points
Nearly every ASoC machine, codec, CPU DAI, platform, topology, DAPM, DPCM, and jack user integrates through this header. It is the shared contract for static machine descriptions, device-tree parsing, component registration, runtime callback sequencing, mixer controls, and card lifecycle.

## Risks
The control-builder macros store pointers to compound-literal helper structs in `private_value`, so they are intended for static initializer use where lifetime is valid. DAI link component counts and arrays must match, especially for multi-CPU/multi-codec links and channel maps. Lock helpers require correct card/runtime object type and nesting. Optional subsystems such as PM sleep, compressed audio, AC97 bus, PCI, topology, and debugfs alter available behavior through stubs or conditional fields.

## Test and Build Signals
Build signals include broad ASoC coverage across machine, codec, platform, topology, AC97, compressed-audio, PCI, PM, and debugfs configurations. Runtime signals include successful card/component registration, correct DAI link matching, PCM/compress device creation, mixer controls working through get/put/info handlers, valid DT parsing, clean suspend/resume and poweroff, no lockdep warnings, and correct rollback when stream setup fails.
