# Research: sources/linux/sound/firewire/fireface/amdtp-ff.c

## Purpose

Implements the Fireface AMDTP payload codec for PCM-only, no-CIP-header streams used by RME Fireface devices.

## Important APIs and Data Structures

`struct amdtp_ff` stores PCM channel count. Public functions are `amdtp_ff_set_parameters()`, `amdtp_ff_add_pcm_hw_constraints()`, and `amdtp_ff_init()`. Local helpers copy S32 PCM samples to/from little-endian packet payloads and write silence.

## Control Flow

Parameter setup rejects running streams, stores channel count, and configures one event per data block. Input-context processing reads captured samples; output-context processing writes playback samples or silence. Initialization selects the proper payload processor for stream direction.

## Dependencies

Depends on `ff.h`, ALSA PCM runtime buffers, and generic `amdtp_stream_*` APIs. It uses `CIP_BLOCKING`, `CIP_UNAWARE_SYT`, and `CIP_NO_HEADER` flags.

## Integration Points

Used by `ff-stream.c` to initialize and parameterize Fireface tx/rx streams before adding them to the duplex AMDTP domain.

## Risks

The code masks captured samples with `0xffffff00`, so format assumptions are fixed at 24 significant bits in 32-bit containers. Channel count and data block quadlets must match the selected Fireface spec or packet layout corrupts PCM.

## Test and Build Signals

Signals include valid stream initialization, ALSA msbits constraints, correct capture/playback audio at all channel modes, and silence insertion when playback has no active PCM substream.
