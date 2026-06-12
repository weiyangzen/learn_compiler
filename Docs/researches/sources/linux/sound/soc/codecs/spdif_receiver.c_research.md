# Research: sources/linux/sound/soc/codecs/spdif_receiver.c

## Purpose
This file provides a dummy ASoC codec for S/PDIF digital-input receiver use cases where the CPU/controller handles the real hardware and no external codec register interface exists.

## Important APIs/data structures
`dir_widgets` exposes one DAPM input, `"spdif-in"`. `dir_routes` routes it to the capture stream. `soc_codec_spdif_dir` is a minimal component driver with DAPM metadata, idle bias, power-down timing, and endian awareness. `dir_stub_dai` defines the `"dir-hifi"` capture-only DAI with broad channel, rate, and format capabilities, including IEC958 subframe format.

## Control flow
The platform probe calls `devm_snd_soc_register_component()` with the component and DAI. There are no runtime callbacks, register writes, or power sequencing; ASoC only needs this codec endpoint to complete the DAI link graph.

## Dependencies
The file depends on Linux platform driver/module infrastructure, OF matching, and ASoC/PCM headers.

## Integration points
Device tree uses `compatible = "linux,spdif-dir"`. Machine drivers bind a CPU DAI to `"dir-hifi"` capture and can route `"spdif-in"` as the physical endpoint.

## Risks
The DAI advertises very broad capabilities: 1 to 384 channels and rates up to 768 kHz plus 128 kHz. Real controller hardware may support less, so machine/CPU drivers must constrain the link. Because this is a stub, it cannot validate incoming clocking or S/PDIF status.

## Test/build signals
Build signal is module compilation and OF table generation. Runtime signal is successful platform probe and ALSA card registration for capture-only S/PDIF links.
