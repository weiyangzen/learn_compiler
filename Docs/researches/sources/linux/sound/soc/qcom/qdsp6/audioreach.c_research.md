# Research: sources/linux/sound/soc/qcom/qdsp6/audioreach.c

## Purpose

This file implements AudioReach/APM helper routines for QDSP6 audio graphs. It allocates GPR/APM packets, serializes graph-open payloads from in-kernel topology lists, sends commands synchronously, programs media format and module-specific parameters, sends shared-memory compressed/PCM format and EOS commands, and cleans graph buffers.

## Important APIs/data structures

- Internal packed structs mirror APM graph-open sections: subgraph config, container config, module list, module properties, and module connections.
- `__audioreach_alloc_pkt()` is the common packet allocator; exported wrappers create raw GPR packets, APM packets, and command packets with an `apm_cmd_header`.
- `audioreach_alloc_graph_pkt()` counts subgraphs, containers, modules, and connections, allocates one graph-open payload, lays out sections sequentially, and populates them.
- `audioreach_send_cmd_sync()` and `audioreach_graph_send_cmd_sync()` serialize command submission through a mutex and wait queue.
- `audioreach_set_media_format()` dispatches by `module_id` to PCM, I2S, DisplayPort, codec DMA, shared memory, gain, logging, SAL, MFC, gapless, speaker protection, and raw module-config handlers.
- `audioreach_compr_set_param()`, `audioreach_gain_set_vol_ctrl()`, `audioreach_send_u32_param()`, `audioreach_shared_memory_send_eos()`, and `audioreach_graph_free_buf()` are exported utility APIs.

## Control flow

Packet allocation fills GPR header fields, optional APM command header fields, and returns a zeroed packet buffer. Graph open first computes payload sizes from linked lists, allocates an APM graph-open command, writes each parameter block header, then calls `audioreach_populate_graph()` to copy subgraph/container/module/connection data. Runtime format setting enters `audioreach_set_media_format()`, switches on module id, constructs one or more APM `SET_CFG` payloads, and sends them through `q6apm_send_cmd_sync()` or graph-port send helpers. Synchronous send clears the result, sends over GPR device or port, waits for the expected opcode or response opcode, and converts timeout/DSP status to Linux errors.

## Dependencies

The file depends on GPR/APR kernel APIs, ALSA codec/PCM format definitions, Q6APM APIs from `q6apm.h`, and protocol/topology structures from `audioreach.h`. It also uses topology-provided linked lists and module private data.

## Integration points

Q6APM graph code uses the packet allocators and graph-open construction. APM DAI/compressed paths call media format, compressed param, gain, and EOS helpers. Audio topology parsing supplies `audioreach_graph_info`, subgraphs, containers, modules, and per-module private data. Hardware endpoint modules bridge to LPASS interfaces such as I2S, DisplayPort, and codec DMA by filling AudioReach endpoint params.

## Risks

Payload size arithmetic is central and uses flexible arrays plus alignment; off-by-one or wrong alignment can corrupt subsequent parameter blocks. `audioreach_compr_set_param()` allocates only `sizeof(struct apm_sh_module_media_fmt_cmd)` before writing codec-specific payloads for AAC/FLAC/OPUS, which should be checked against expected payload size for non-MP3 formats. Some media-format helpers reject more than four channels even though structures allow larger maps. `audioreach_speaker_protection_vi()` manually frees `pkt` while most helpers use cleanup attributes, so future edits must avoid double-free or leaks. Synchronous command waits are blocking and depend on callbacks updating the exact result opcode.

## Test/build signals

Build signals include `snd-q6apm` linking `audioreach.o` with `q6apm.o` and topology support. Runtime signals include successful graph-open commands, `SET_CFG` success for each module type, no GPR/APM timeout logs, successful compressed playback setup for MP3/AAC/FLAC/OPUS, successful EOS delivery, and clean buffer cleanup on graph teardown.
