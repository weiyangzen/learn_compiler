# Research: sources/linux/sound/soc/sof/amd/acp-probes.c

## Purpose
Implements the AMD ACP host side for SOF debug probes over compressed streams.

## Important APIs/Data Structures
Defines `acp_probes_ops` and exports `acp_probes_register()`/`acp_probes_unregister()`. Uses `struct sof_probes_host_ops`, `struct sof_client_dev`, `struct snd_compr_stream`, and `struct acp_dsp_stream`.

## Control Flow
Startup reserves an ACP stream and returns its tag as the probe stream ID. Set-params binds the compressed DMA buffer, configures stream PTEs, and writes buffer size to scratch memory. IRQ handling in `acp-ipc.c` updates `cstream_posn`; pointer reports it with the DAI capture rate. Shutdown releases the stream and clears `adata->probe_stream`.

## Dependencies
Depends on SOF client infrastructure, compressed stream APIs, ACP stream configuration, and AMD IPC probe position register support.

## Integration Points
Registered from `sof_acp_common_ops.register_ipc_clients` under client name `acp-probes`.

## Risks
The mandatory trigger callback is a no-op, so state changes are delegated to SOF client/probe protocol. A failed set-params releases the stream but callers must tolerate startup state cleanup.

## Test/Build Signals
Requires `CONFIG_SND_SOC_SOF_ACP_PROBES`. Runtime proof is creation of the `acp-probes` client and advancing compressed probe timestamps.
