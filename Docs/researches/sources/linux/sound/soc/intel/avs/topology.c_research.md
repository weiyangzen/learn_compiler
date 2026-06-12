# Research: sources/linux/sound/soc/intel/avs/topology.c

## Purpose
`topology.c` implements AVS-specific ASoC topology parsing and loading. It parses manifest dictionaries, audio formats, module configs, pipeline configs, bindings, path templates, conditional paths, initial configs, NHLT blobs, DAPM widgets/routes, links, DAIs, and controls into `struct avs_tplg` data later consumed by `path.c` and `pcm.c`.

## Important APIs/data structures
- Public APIs are `avs_tplg_new()`, `avs_load_topology()`, and `avs_remove_topology()`.
- Parser descriptors use `struct avs_tplg_token_parser` with token ID, tuple type, destination offset, and parse callback.
- Main topology data lives in `struct avs_tplg` and related structs declared in `topology.h`.
- The parser uses dictionaries keyed by AVS tokens from `<uapi/sound/intel/avs/tokens.h>`.
- ASoC topology callbacks are bundled in `avs_tplg_ops`; control callbacks are registered in `avs_control_ops`.

## Control flow
- Generic vendor-array helpers walk contiguous topology tuple arrays, locate token boundaries, and compute entry sizes.
- Token parsers copy UUID, string, bool, byte, short, and word values into target objects; pointer parsers convert dictionary indices into pointers into previously parsed topology dictionaries.
- `avs_manifest()` parses dictionaries in strict order: libraries, audio formats, base module configs, extended module configs, pipeline configs, bindings, conditional paths, optional initial configs, and optional NHLT configs.
- Extended module config parsing can consume trailing pin-format dictionaries and can assign I2S gateway instance/time-slot from machine data when topology leaves it unset.
- Path template parsing builds nested templates: path template -> path variants -> pipelines -> modules and optional binding references.
- Initial config and NHLT parsers handle raw data sections following tuple metadata and store devm-managed copies.
- Widget load parses path template private data and attaches it to `w->priv`; widget-ready records the final DAPM widget pointer. DAI load assigns FE ops. Link load adjusts DPCM trigger/format policy. Route/widget/link names can be dynamically formatted for single-SSP/single-TDM boards.
- Control load attaches `struct avs_control_data` to mixer private data and initializes inverted controls.

## Dependencies
- Depends on Linux firmware and UUID helpers, ASoC topology APIs, ASoC ACPI machine data, AVS tokens, `avs.h`, `control.h`, `topology.h`, and `utils.h`.
- `pcm.c` provides `avs_dai_fe_ops` used during topology DAI load.
- `control.c` provides AVS volume/mute get/put/info callbacks.
- `utils.h` supplies machine helpers for SSP/TDM dynamic naming.

## Integration points
- `pcm.c` calls `avs_load_topology()` during component probe and later discovers parsed path templates through DAPM widgets.
- `path.c` consumes parsed path, pipeline, module, binding, init-config, and NHLT structures to create live firmware objects.
- Machine-driver data controls dynamic naming and I2S gateway assignment, allowing reusable topology files across boards.
- Firmware files are loaded via `request_firmware()` and passed to `snd_soc_tplg_component_load()`.

## Risks
- Manifest dictionary order is strict; topology generator changes can break parsing even if tokens are valid.
- Pointer parsers trust dictionary indices but reject out-of-range references; missing earlier dictionaries cascade into later parse failures.
- Raw data sections for init configs and NHLT configs require exact size accounting and alignment.
- Dynamic `%d` naming only supports single SSP and single TDM configurations; multi-link boards fall back to literal topology names.
- Path templates with nested pipelines/modules/bindings are complex; malformed private data can fail during parse or later during path creation.

## Test/build signals
- Build requires AVS token definitions, ASoC topology support, and matching control/PCM symbols.
- Topology load logs identify manifest, dictionary, widget, pipeline, and path parse failures.
- Runtime validation should load real AVS topology firmware, create FE/BE streams, and confirm DAPM widget path templates lead to successful `avs_path_create()`.
- Control tests should verify topology mixer IDs map to live peakvol modules.
