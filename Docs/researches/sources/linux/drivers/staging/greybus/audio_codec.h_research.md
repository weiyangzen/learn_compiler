# Research: sources/linux/drivers/staging/greybus/audio_codec.h

## Purpose
`audio_codec.h` defines the shared Greybus audio codec/module data model and declares cross-file APIs for topology parsing, codec module registration, Greybus audio protocol helpers, and APBridgeA protocol helpers.

## Important APIs/data structures
- Defines device masks, jack masks, codec states, and stream direction bits.
- `struct gbaudio_codec_info` tracks the SoC component, module list, DAI list, and locks.
- `struct gbaudio_module_info` stores module identity, manager ID, device masks, jack state, management/data connections, topology offsets, ALSA controls/widgets/routes/DAIs, and topology data.
- `struct gbaudio_data_connection`, `struct gbaudio_control`, `struct gbaudio_widget`, and `struct gbaudio_codec_dai` are shared by codec, module, and topology code.

## Control flow
This header has no runtime logic but shapes the flow: `audio_module.c` fills `gbaudio_module_info`, `audio_topology.c` populates topology-derived fields, `audio_codec.c` registers/unregisters modules, and protocol helpers operate on Greybus connections declared here.

## Dependencies
Depends on Greybus core headers, ALSA SoC, and ALSA jack headers. Many protocol structs referenced by prototypes come from Greybus audio definitions included through `<linux/greybus.h>`.

## Integration points
This is the main internal contract for the Greybus audio stack. It connects separate modules built as `gb-audio-codec`, `gb-audio-module`, `gb-audio-gb`, and `gb-audio-apbridgea`.

## Risks
The header exposes many mutable fields across translation units, so invariants such as list membership, topology lifetime, and stream state are distributed. `MAX_DAIS` is 2, while the codec implementation currently exposes a single DAI. Several comments indicate provisional device-ID and topology ownership decisions.

## Test/build signals
Build success across all Greybus audio objects is the main signal. Runtime signals include coherent module registration, topology parsing, ALSA control mapping, and protocol helper calls using these shared structures.
