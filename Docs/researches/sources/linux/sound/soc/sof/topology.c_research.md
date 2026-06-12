# Research: sources/linux/sound/soc/sof/topology.c

## Purpose
This file loads SOF topology firmware blobs into ASoC, parses SOF vendor tokens, builds SOF runtime objects for controls, widgets, routes, PCMs, and DAI links, and completes IPC-specific topology setup.

## Important APIs/Data Structures
Important APIs include `sof_update_ipc_object`, token getters such as `get_token_u32`, `get_token_string`, `get_token_dai_type`, `vol_compute_gain`, and `snd_sof_load_topology`. Runtime objects include `snd_sof_control`, `snd_sof_widget`, `snd_sof_pcm`, `snd_sof_route`, `snd_sof_pipeline`, and `snd_sof_dai_link`. Topology callback tables include `sof_tplg_ops` and `sof_dspless_tplg_ops`.

## Control Flow
Token helpers parse UUID, string, and numeric vendor arrays into object fields or tuple arrays. Control load allocates SOF controls, sets volume tables, handles LED metadata, and attaches control private data. Widget ready allocates SOF widgets, parses pin/audio tokens, connects DAI widgets, handles scheduler pipelines, and binds events. DAI load allocates PCM objects and page-table buffers. Link load parses BE DAI type and DAI-specific token sets. After all topology fragments are loaded, `sof_complete` builds IPC-specific control/widget data, associates widgets with pipelines, optionally verifies topology setup/teardown, and sets up static pipelines.

## Dependencies
It depends on ALSA SoC topology, SOF IPC topology ops, SOF audio helpers, firmware loading, TLV metadata, and function-topology callbacks from machine drivers.

## Integration Points
`snd_sof_load_topology` is called during SOF card creation. IPC3/IPC4 implementations provide token lists and setup/free callbacks. Machine drivers can supply function topology fragments instead of a monolithic topology.

## Risks
Malformed topology private arrays can fail parsing or allocate incorrect tuple counts. Dynamic pipelines reject volatile controls. DAI widget matching depends on stream-name ordering. The inspected source has apparent duplicate statements in `sof_control_load_enum`, `sof_dai_load`, and an error log block, which are build-review signals.

## Test/Build Signals
Build should cover normal and dspless topology ops. Runtime tests need monolithic and function topologies, malformed token arrays, DAI link matching, dynamic pipeline verification via `SOF_DBG_VERIFY_TPLG`, LED controls, and cleanup after partial load failure.
