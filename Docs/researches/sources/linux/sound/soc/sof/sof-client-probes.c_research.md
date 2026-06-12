# Research: sources/linux/sound/soc/sof/sof-client-probes.c

## Purpose
This file implements the SOF probes auxiliary client. It exposes a compressed capture DAI and debugfs files so users can start a probe extraction stream, list available or active probe points, add probe points, and remove probe points through IPC3 or IPC4 probe backends.

## Important APIs/Data Structures
The central private object is `struct sof_probes_priv` from `sof-client-probes.h`, carrying the ASoC card, selected host and IPC operation tables, debugfs dentries, and the active extractor stream tag. `sof_probes_host_ops` supplies platform stream callbacks, while `sof_probes_ipc_ops` supplies firmware probe IPC operations. The file registers `sof_probes_component`, `sof_probes_dai_drv`, and `sof_probes_compressed_ops`.

## Control Flow
Auxiliary probe first checks the `enable` module parameter, validates platform callbacks, selects IPC3 or IPC4 operations, registers an ASoC component and card, creates debugfs control files, and enables runtime PM. Compressed startup gets the SOF core module and host stream tag. `set_params` allocates SG pages, configures the host stream, boots DSP firmware, and initializes firmware probes. Shutdown removes active probe points, deinitializes firmware probes, frees pages, shuts down the host stream, and drops the core module reference.

## Dependencies
It depends on SOF client helpers, ASoC compressed stream APIs, debugfs, runtime PM, `parse_int_array_user`, and the IPC-specific `ipc3_probe_ops` or `ipc4_probe_ops`.

## Integration Points
The driver binds auxiliary names `snd_sof.hda-probes` and `snd_sof.acp-probes`. Host platforms pass `sof_probes_host_ops` via auxiliary platform data. The debugfs root is provided by the SOF core client API.

## Risks
Probe controls return `-ENOENT` unless a compressed extractor stream is running. Debugfs input layout must match `struct sof_probe_point_desc`. The code overwrites `priv->dfs_points` when creating `probe_points_available`, so remove paths only track the last dentry plus `probe_points_remove`.

## Test/Build Signals
Build coverage needs `CONFIG_SND_SOC_SOF_CLIENT` and at least one probe IPC backend. Runtime testing should exercise compressed capture open/close, debugfs add/remove, firmware crash state rejection, and PM autosuspend behavior.
