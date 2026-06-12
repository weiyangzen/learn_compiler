# Research: sources/linux/sound/soc/intel/avs/path.c

## Purpose
`path.c` materializes AVS topology path templates into live DSP pipelines, modules, bindings, conditional paths, and pipeline state transitions. It is the core bridge between parsed topology data, PCM hardware parameters, firmware IPCs, NHLT endpoint blobs, and runtime mixer controls.

## Important APIs/data structures
- Public lifecycle APIs are `avs_path_create()`, `avs_path_free()`, `avs_path_bind()`, `avs_path_unbind()`, `avs_path_reset()`, `avs_path_pause()`, and `avs_path_run()`.
- Constraint and control APIs are `avs_path_set_constraint()`, `avs_peakvol_set_volume()`, and `avs_peakvol_set_mute()`.
- Runtime objects from `path.h` are `struct avs_path`, `struct avs_path_pipeline`, `struct avs_path_module`, and `struct avs_path_binding`.
- Topology inputs are `struct avs_tplg_path_template`, `struct avs_tplg_path`, `struct avs_tplg_pipeline`, `struct avs_tplg_module`, `struct avs_tplg_binding`, and module extension configs.
- Module creation dispatch is keyed by firmware module UUIDs such as copier, peakvol/gain, mux, micsel, up/down mixer, SRC, AEC, ASRC, WoV, and WHM.

## Control flow
- `avs_path_create()` finds a topology path variant matching FE and BE hardware parameters, serializes creation under `path_mutex` and `comp_list_mutex`, creates the path, and walks conditional-path templates to create extra paths between already-instantiated sources and sinks.
- Path initialization creates firmware pipelines first, then modules inside each pipeline, then binding descriptors. `avs_path_arm()` resolves cross-path binding targets and binds adjacent modules inside each pipeline.
- Module creation resolves the firmware module ID by UUID, allocates an instance ID through lower DSP helpers, builds the module-specific config payload, sends module init IPC, and then sends any topology initial configs.
- Copier and WHM modules fill gateway config using topology NHLT overrides or ACPI NHLT lookup/default data, initialize connector node IDs, and optionally append alternate-HDA DMA TLVs.
- FE-to-BE or cross-path binding calls `avs_path_bind_prepare()` to update copier sink format for nonzero source pins before issuing `avs_ipc_bind()`.
- State functions walk pipelines in appropriate order: reset runs forward, pause runs reverse, run filters by topology trigger and runs forward. Conditional paths pause when either side pauses and run only after both source and sink are running.

## Dependencies
- Uses `avs.h`, `control.h`, `path.h`, `topology.h`, `messages.h`, ACPI NHLT helpers, ALSA PCM params, and ASoC DAPM/control data.
- Relies on DSP helper APIs such as `avs_dsp_create_pipeline()`, `avs_dsp_init_module()`, `avs_dsp_delete_pipeline()`, and `avs_dsp_delete_module()`.
- Relies on IPC wrappers from `messages.c` for pipeline state, bind/unbind, copier sink-format, peakvol volume/mute, and initial configs.
- Uses `adev->comp_list`, `adev->path_list`, `adev->modcfg_buf`, platform attributes, and synchronization primitives from `struct avs_dev`.

## Integration points
- `pcm.c` creates, binds, prepares, runs, pauses, resets, and frees paths as PCM FE/BE streams move through ALSA callbacks.
- `topology.c` supplies all templates, variants, module configs, bindings, and init-config payloads.
- `control.c` mixer callbacks can update peakvol modules through the exported set helpers.
- ACPI NHLT data and board topology naming decide gateway blobs and I2S/DMIC constraints.

## Risks
- Creation is multi-stage and only partially unwinded through firmware delete calls; failures during module or binding setup must not leave leaked firmware resources.
- Format matching requires exact rate, channels, bit depth, and valid bit depth; topology omissions lead to `-ENOENT` at stream setup.
- Conditional path management depends on correct source/sink template IDs across topology components and serialized path-list access.
- Gateway blob size and dword alignment are strict; invalid NHLT blobs reject path creation.
- Some source snapshot lines show duplicate assignments/braces, so compile validation is important for this subtree.

## Test/build signals
- Stream startup/hw_params should create paths without `no matching variant found`, `module-type create failed`, or bind errors.
- Playback/capture trigger tests should show correct run/pause/reset transitions and no stale conditional paths.
- Topologies with I2S, DMIC, HDA, alternate HDA, WHM, peakvol, and AEC/reference paths exercise the high-risk branches.
- Suspend/resume tests through `pcm.c` validate that paths can be destroyed and rebuilt cleanly.
