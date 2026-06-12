# Research: sources/linux/sound/soc/sof/sof-client-probes.h

## Purpose
This header defines the shared SOF probe-client contracts used by the probes auxiliary driver and IPC-specific probe implementations.

## Important APIs/Data Structures
`struct sof_probes_host_ops` abstracts host compressed-stream operations: startup, shutdown, set parameters, trigger, and pointer. `struct sof_probe_point_desc` describes a firmware probe point with buffer ID, purpose, and stream tag. `enum sof_probe_info_type` selects active versus available probe-point queries. `struct sof_probes_ipc_ops` abstracts firmware-facing probe operations, including init/deinit, point enumeration, optional printing, addition, and removal. `struct sof_probes_priv` stores debugfs dentries, the ASoC card, IPC-private data, the extractor stream tag, and selected operation tables.

## Control Flow
The header itself has no executable flow. At runtime, `sof-client-probes.c` fills `sof_probes_priv`, calls host ops during compressed stream lifecycle, and calls IPC ops from stream setup/shutdown and debugfs file operations.

## Dependencies
It forward declares ALSA compressed-stream types, ASoC DAI types, SOF client devices, and debugfs dentries. The external `ipc3_probe_ops` and `ipc4_probe_ops` declarations depend on their respective IPC probe implementations being built.

## Integration Points
This is the contract between platform-specific probe host stream code, IPC3/IPC4 probe code, and the generic probes client driver.

## Risks
Callback tables must be fully populated by the provider. The structures are ABI-internal, so mismatched assumptions about descriptor layout or stream tag lifetime can break debugfs control operations.

## Test/Build Signals
Compile tests should cover both IPC3 and IPC4 configurations. Runtime signal comes from successful probe-client registration and usable `probe_points`, `probe_points_available`, and `probe_points_remove` debugfs files.
