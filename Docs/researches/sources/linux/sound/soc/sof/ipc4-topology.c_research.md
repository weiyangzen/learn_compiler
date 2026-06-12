# Research: sources/linux/sound/soc/sof/ipc4-topology.c

## Purpose
`ipc4-topology.c` is the central IPC4 topology implementation for SOF. It parses topology tokens, builds IPC4 private data for widgets and controls, prepares module initialization payloads from PCM parameters, creates/frees firmware pipelines and module instances, binds/unbinds module routes, configures DAIs, parses topology manifests, and exports the `ipc4_tplg_ops` operation table.

## Important APIs/data structures
- Exports `ipc4_tplg_ops`, the IPC4 `struct sof_ipc_tplg_ops` implementation.
- Exports helper functions `sof_ipc4_find_swidget_by_ids()` and `sof_ipc4_copier_is_single_bitdepth()`.
- Uses token tables for scheduler, pipeline, IPC4 component, input/output audio formats, copier, DAI, gain, SRC, ASRC, and component extension tokens.
- Uses IPC4 private structs from `ipc4-topology.h`: `sof_ipc4_pipeline`, `sof_ipc4_copier`, `sof_ipc4_gain`, `sof_ipc4_mixer`, `sof_ipc4_src`, `sof_ipc4_asrc`, `sof_ipc4_process`, and control payload structs.
- Uses IDAs for pipeline IDs and ALH multi-gateway group IDs.
- Uses firmware manifest module data from `struct sof_ipc4_fw_module` to set module IDs, domains, instance limits, init-config type, and CPC.

## Control flow
- Topology load starts with token parsing through `ipc4_token_list` and widget-specific token lists in `tplg_ipc4_widget_ops`.
- Widget setup functions allocate IPC4 private data by DAPM type:
  - AIF/buffer widgets become host or module copiers.
  - DAI widgets become DAI copiers with DAI type/index and gateway configuration.
  - Scheduler widgets become IPC4 pipelines.
  - PGA, mixer, SRC, ASRC, and effect widgets become gain/mixer/SRC/ASRC/process module configs.
- `sof_ipc4_widget_setup_msg()` resolves the widget UUID to a firmware module, builds the module init IPC header, sets core and scheduling-domain extension bits, and stores module info on the widget.
- Prepare functions select matching input/output formats from topology for the active PCM parameters, update pipeline parameters for downstream widgets, compute gateway buffer sizes, collect NHLT blobs, build copier/process payloads, and update pipeline memory/CPC usage.
- Runtime widget setup assigns instance IDs, creates pipelines, initializes module instances, and sets controls. Widget free tears down modules/pipelines and returns IDs.
- Route setup allocates source/destination queue IDs, optionally sends copier sink-format config for nonzero source queues, then sends IPC4 module bind. Route free sends unbind where needed and releases queue IDs.
- DAI config updates gateway node IDs or ChainDMA link IDs for hw_params/hw_free lifecycle.
- Manifest parsing validates topology ABI fields and imports NHLT data from topology if BIOS NHLT is absent.
- Link setup sets default DPCM trigger ordering for FE/BE links.

## Dependencies
- Depends heavily on SOF topology core helpers such as `sof_update_ipc_object()`, widget/control/route lists, PCM free/setup helpers, and SOF IPC send helpers.
- Depends on IPC4 loader state for module UUID lookup and CPC lookup.
- Depends on ALSA topology token definitions, PCM params, DAPM widgets/paths, Intel NHLT helpers when ACPI/NHLT are enabled, and IPC4 header bitfield macros.
- Depends on `tplg_ipc4_control_ops` from `ipc4-control.c` and on PCM code consuming pipeline/copier private data.

## Integration points
- `ipc4_tplg_ops` is the primary registration point for IPC4 topology support in SOF core.
- Produces the private data used later by `ipc4-pcm.c` for triggers, DAI link fixups, ChainDMA, pointer/delay, and stream setup.
- Produces control IPC templates later used by `ipc4-control.c`.
- Reads firmware libraries/modules parsed by `ipc4-loader.c`.
- Integrates with platform DAI configuration and NHLT blobs for SSP, DMIC, HDA, and ALH gateways.

## Risks
- Audio-format matching is strict and topology-driven; missing pin formats, unsupported sample types, inconsistent pin indices, or multi-format DAIs without a unique choice lead to `-EINVAL`.
- Pipeline memory usage and CPC are inferred from IPC4 object-size constants plus manifest data; wrong IBS/OBS or missing CPC can affect firmware clock scaling.
- Route queue ID management mixes topology pin bindings and IDA allocation; inconsistent use can leak IDs or bind the wrong queues.
- ChainDMA requires coordinated flags across host and link pipelines and bypasses normal copier/route setup.
- ALH multi-gateway setup depends on matching stream names and channel masks across widgets.
- The inspected source contains visible malformed duplicate/bracing artifacts in several regions, including around card component string update, NHLT fallback, and process output-format selection; this is a strong compile-risk signal for this snapshot.

## Test/build signals
- Full build of SOF IPC4 topology is required to validate token tables, operation table wiring, conditional ACPI/NHLT sections, and syntax.
- Topology load tests should cover every supported widget type, module UUID lookup, module instance allocation limits, control setup, route bind/unbind, and widget teardown.
- PCM hw_params tests should cover playback/capture, SRC/ASRC/process modules, DAI copier NHLT selection, ALH aggregation, ChainDMA, and mismatched topology formats.
- Suspend/resume and xrun tests should verify `tear_down_all_pipelines` and route/widget cleanup keep firmware and driver state synchronized.
