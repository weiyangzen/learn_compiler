# Research: sources/linux/sound/firewire/amdtp-stream.h

## Purpose
This header defines the common AMDTP/CIP streaming contract used by ALSA FireWire audio drivers. It describes stream directions, CIP quirks, packet descriptors, PCM coupling, and multi-stream `amdtp_domain` coordination.

## Important APIs/Data Structures
`enum cip_flags` captures device protocol quirks such as blocking mode, missing headers, wrong DBC fields, jumbo payloads, and SYT-unaware streams. `struct amdtp_stream` owns the FireWire ISO context, packet buffer, CIP state, PCM pointers, protocol-private backend data, and domain membership. `struct pkt_desc` describes one packet's cycle, SYT, data blocks, and payload pointer. `struct amdtp_domain` groups streams so duplex or multi-stream devices start, stop, and report PCM position coherently.

## Control Flow
Drivers initialize streams with `amdtp_stream_init()`, configure them with `amdtp_stream_set_parameters()`, attach them to a domain with `amdtp_domain_add_stream()`, then start the domain. PCM callbacks use `amdtp_stream_pcm_prepare()`, `amdtp_stream_pcm_trigger()`, `amdtp_domain_stream_pcm_pointer()`, and `amdtp_domain_stream_pcm_ack()`.

## Dependencies
The header depends on Linux FireWire types, ALSA PCM types, work queues, waits, mutexes, and `packets-buffer.h`. Protocol backends supply `process_ctx_payloads` callbacks and optional protocol-private storage.

## Integration Points
BeBoB, DICE, Digi00x, and other FireWire drivers include this API through AM824-specific wrappers or custom protocol implementations. The domain API is the synchronization point between ALSA PCM state and FireWire ISO packet scheduling.

## Risks
Incorrect CIP flag selection can hide or falsely report discontinuities. Domain readiness waits can timeout if one stream never begins processing. The inline running/error tests depend on `context` and `packet_index` conventions established by the implementation.

## Test/Build Signals
Compile coverage comes from FireWire ALSA modules using AMDTP. Runtime signals include successful PCM open/prepare/trigger, stable pointer advancement, no packet-queue error, and domain readiness within driver-specific timeouts.
