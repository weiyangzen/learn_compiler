# Research: sources/linux/sound/soc/codecs/spdif_transmitter.c

## Purpose
This file provides a dummy ASoC codec for S/PDIF digital-output transmitter configurations where the controller supplies the hardware implementation and no physical codec driver is needed.

## Important APIs/data structures
`dit_widgets` defines the `"spdif-out"` DAPM output. `dit_routes` connects the playback stream to that output. `soc_codec_spdif_dit` is the component driver, while `dit_stub_dai` defines playback-only `"dit-hifi"` with broad sample rate, format, and channel capabilities.

## Control flow
`spdif_dit_probe()` registers the component and DAI with `devm_snd_soc_register_component()`. The file has no stream callbacks, regmap, or hardware state; after probe, ASoC treats it as a passive playback endpoint.

## Dependencies
The file depends on platform driver/module infrastructure, OF matching, ASoC, and PCM format definitions.

## Integration points
The platform device name is `spdif-dit`, the OF compatible is `linux,spdif-dit`, and the module alias is `platform:spdif-dit`. Machine drivers use the `"dit-hifi"` DAI and route to `"spdif-out"`.

## Risks
Advertised capabilities are intentionally generic and may exceed the CPU S/PDIF block. It also does not advertise IEC958 subframe format, unlike the receiver stub, so users expecting raw subframe playback need controller-side support or a different format path.

## Test/build signals
Build signal is successful module compilation. Runtime signal is platform probe and card registration with a playback route from CPU DAI to `"spdif-out"`.
