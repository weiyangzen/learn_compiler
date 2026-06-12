# Research: sources/linux/sound/soc/sof/ipc3-topology.c

## Purpose
This file implements IPC3 topology parsing and runtime topology operations. It maps topology tokens to IPC3 structures, creates/free widgets and routes, configures DAI links, sets up controls, completes pipelines, and handles full pipeline setup/teardown for boot and suspend/resume.

## Important APIs/data structures
The exported ops object is `ipc3_tplg_ops`. Major data includes token arrays for buffers, DAIs, links, schedulers, pipelines, volumes, SRC/ASRC, processes, PCM, component config, Intel/AMD/MediaTek/i.MX DAI types, and `ipc3_token_list`. Widget behavior is registered in `tplg_ipc3_widget_ops`. Helper data structures include `struct sof_widget_data` and `struct sof_process_types`.

## Control flow
Topology parsing uses token lists to populate IPC3 component and DAI configuration structures. Widget setup functions allocate specific IPC messages for host, tone, mixer, pipeline, buffer, SRC, ASRC, mux, PGA, process, and DAI widgets. Runtime setup sends the widget IPC message, route setup sends buffer/component connections, and pipeline completion sends complete messages. Full setup iterates static widgets, routes, and scheduler widgets, with firmware ABI differences for older pipeline completion. Teardown frees non-scheduler widgets, handles leftover paused pipelines, frees schedulers last to manage secondary core power, clears route setup state, and reports leaked widget use counts.

## Dependencies
The file depends on UAPI SOF topology tokens, ALSA topology/DAPM types, PCM params, SOF audio data structures, IPC3 control ops, IPC transmit helpers, and platform DAI configuration structures.

## Integration points
`ipc3_ops.tplg` references this ops table. The generic SOF topology loader calls its token list, widget, control, route, DAI, manifest, link setup, pipeline setup, and teardown callbacks. PCM fixup later consumes DAI private data prepared here.

## Risks
Topology ABI compatibility is enforced but older topologies without ABI data are accepted. Many DAI and widget paths depend on correct private data sizes and token mappings; malformed topology can fail setup or produce wrong hardware constraints. Suspend teardown has firmware-version-specific behavior, making regressions likely around dynamic/static pipeline combinations.

## Test/build signals
Build signals include all token and widget ops compiling. Runtime signals include topology ABI logs, successful widget/control/route IPCs, completed pipelines, valid DAI configs, working suspend/resume pipeline restoration, and no leaked widget use-count errors.
