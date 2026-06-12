# Research: sources/linux/include/sound/hdaudio_ext.h

## Purpose
This header extends the generic HDA core for HDAudio Extended capabilities, especially Intel-style multilink, coupled/decoupled streams, processing-pipe support, and extended codec driver registration.

## Important APIs/Data Structures
Important declarations include `snd_hdac_ext_bus_init`, `snd_hdac_ext_bus_exit`, `snd_hdac_ext_bus_device_remove`, PP capability enable helpers, multilink discovery helpers, `enum hdac_ext_stream_type`, `struct hdac_ext_stream`, `struct hdac_ext_link`, `struct hdac_ext_codec_ops`, `struct hda_dai_map`, and `struct hdac_ext_dma_params`. Stream APIs assign, release, decouple, start, clear, reset, and set up extended streams. Link APIs power links and bind or clear stream IDs.

## Control Flow
Extended bus setup initializes the base `hdac_bus`, parses extended capabilities, discovers links, and creates extended stream wrappers around base streams. Audio flows may assign host, link, or coupled streams; decouple when DSP/offload paths need independent host and link DMA; configure stream IDs on links; then start/clear/reset streams. Link users acquire power with get/put-style helpers and release during teardown.

## Dependencies
The header depends on `hdaudio.h` types and register constants from `hda_register.h` through the included base header. It also relies on Linux list/refcount primitives provided by includers through the base HDA core.

## Integration Points
This is the bridge for ASoC HDA, DSP, SoundWire/HDA link coordination, and extended codec drivers. It maps HDA DAIs and DMA parameters into the lower-level HDA bus and stream structures.

## Risks
Coupled versus decoupled stream state is easy to corrupt if host/link lifetimes diverge. Link power reference counting must match stream routing or codecs may disappear. Multilink capability parsing must guard unsupported controller generations.

## Test/Build Signals
Build signals are extended-HDA and ASoC HDA configurations. Runtime signals include multilink detection, DSP/offload stream routing, link power transitions, stream ID programming, and clean removal without leaked extended links or streams.
