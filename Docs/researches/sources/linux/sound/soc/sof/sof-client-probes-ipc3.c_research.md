# Research: sources/linux/sound/soc/sof/sof-client-probes-ipc3.c

## Purpose
Implements IPC3-specific probe operations for the generic SOF probes client.

## Important APIs/Data Structures
Exports `ipc3_probe_ops`. Defines packed IPC3 probe DMA, info, point-add, and point-remove message structures using `struct sof_ipc_cmd_hdr`, `struct sof_ipc_reply`, and `struct sof_probe_point_desc`.

## Control Flow
Init allocates a one-DMA `SOF_IPC_PROBE_INIT` message with stream tag and buffer size. Deinit sends `SOF_IPC_PROBE_DEINIT`. Info sends point or DMA info requests and copies returned flexible-array data. Add/remove allocate flexible messages, copy descriptors or buffer IDs, send no-reply IPCs, and free temporary memory.

## Dependencies
Depends on SOF client IPC APIs, SOF IPC3 global probe command definitions, ALSA/SOF headers, and generic probes interfaces.

## Integration Points
The generic probes client selects `ipc3_probe_ops` for IPC3 firmware and uses it to initialize extraction/injection DMA and manage probe points.

## Risks
Flexible-array allocation sizes must match `num_desc`/`num_buffer_id`. Available-probe info is not supported for IPC3 and returns `-EOPNOTSUPP`. Firmware reply `rhdr.error` must be checked with transport return.

## Test/Build Signals
Validation includes probe init/deinit pairing, active probe point listing, add/remove operations, unsupported available-probe query handling, and memory-allocation failure paths.
