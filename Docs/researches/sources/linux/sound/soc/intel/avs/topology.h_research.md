# Research: sources/linux/sound/soc/intel/avs/topology.h

## Purpose
`topology.h` declares the in-memory AVS topology model produced by `topology.c` and consumed by `path.c`, `pcm.c`, and controls. It mirrors firmware/topology concepts such as libraries, audio formats, module configs, pipelines, bindings, path templates, path variants, initial configs, and NHLT configs.

## Important APIs/data structures
- `struct avs_tplg` is the root object and contains topology name/version, component pointer, dictionary arrays/counts, and a list of DAPM path templates.
- Dictionary entries include `struct avs_tplg_library`, `struct avs_tplg_modcfg_base`, `struct avs_tplg_modcfg_ext`, `struct avs_tplg_pplcfg`, `struct avs_tplg_binding`, `struct avs_tplg_init_config`, and `struct avs_tplg_nhlt_config`.
- Runtime graph templates include `struct avs_tplg_path_template`, `struct avs_tplg_path`, `struct avs_tplg_pipeline`, and `struct avs_tplg_module`.
- `enum avs_tplg_trigger` currently defines `AVS_TPLG_TRIGGER_AUTO`.
- Public functions are `avs_tplg_new()`, `avs_load_topology()`, and `avs_remove_topology()`.

## Control flow
- The header defines ownership relationships: topology owns dictionaries and path templates; path templates own variants; variants own pipeline templates; pipelines own module templates and binding pointers.
- `topology.c` allocates and links these objects during topology load.
- `path.c` traverses the same hierarchy to instantiate firmware pipelines, modules, and bindings.

## Dependencies
- Includes `<linux/list.h>` and `messages.h`, so it uses AVS firmware ABI types such as `struct avs_audio_format`, module UUID-related configs, and `union avs_virtual_index`.
- Forward-declares `struct snd_soc_component` but stores DAPM widget pointers and ACPI NHLT blob pointers in concrete structs through included/transitive types.

## Integration points
- `pcm.c` stores `struct avs_tplg_path_template *` in per-stream data after discovering it from DAPM widgets.
- `path.c` consumes module/pipeline/path configs directly and also follows topology owner pointers to find controls and init configs.
- `topology.c` populates every field and list declared here from firmware topology files.

## Risks
- Many fields are pointers into devm-managed topology dictionaries; lifetime must be tied to the ASoC card/component.
- Index-to-pointer parsing in `topology.c` assumes dictionaries are loaded before references are resolved.
- `struct avs_tplg_modcfg_ext` is a large union keyed by module UUID; consumers must read the correct union member for the module type.
- Conditional path IDs reference topology names and template IDs, so stale names can break runtime path linking.

## Test/build signals
- Compile coverage catches struct field drift between topology parsing and path creation.
- Loading representative topologies should populate all dictionary counts and path-template lists without parse errors.
- Stream tests validate that parsed FE/BE formats and module configs match PCM hardware parameters.
