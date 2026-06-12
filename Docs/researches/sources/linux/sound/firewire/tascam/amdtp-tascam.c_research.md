# Research: sources/linux/sound/firewire/tascam/amdtp-tascam.c

## Purpose
This file implements the TASCAM-specific AMDTP packet protocol for PCM data and status messages.

## Important APIs/Data Structures
Exports are `amdtp_tscm_init()`, `amdtp_tscm_set_parameters()`, and `amdtp_tscm_add_pcm_hw_constraints()`. The private `struct amdtp_tscm` stores fixed PCM channel count. Incoming packets use extra data channels for event counter/status, and outgoing packets use fixed FDF behavior.

## Control Flow
Parameter setup refuses running streams, adds two extra data channels for device-to-host streams, and delegates to `amdtp_stream_set_parameters()`. PCM helpers copy S32 samples between ALSA buffers and big-endian packet payloads, skipping the status/event channel on capture. Incoming payload processing reads PCM and then status messages; status changes for selected indexes are queued to hwdep. Outgoing payload processing writes PCM or silence.

## Dependencies
The file depends on generic AMDTP stream APIs, ALSA PCM runtime layout, Tascam hwdep state/queue fields, endian helpers, and FireWire TASCAM UAPI structures.

## Integration Points
`tascam-stream.c` initializes TX/RX AMDTP streams with this protocol. `tascam-pcm.c` relies on the PCM constraints and stream callbacks. `tascam-hwdep.c` reads the status cache and queued control changes populated here.

## Risks
Status queue insertion has bounded storage and no explicit overrun handling. `read_status_messages()` dereferences `tscm->hwdep`, so stream processing assumes the hwdep device has been created before streaming begins. Packet layout is fixed to TASCAM-specific channel positions.

## Test/Build Signals
Build coverage is through the Tascam module. Runtime signals include correct S32 PCM transfer, status cache updates visible through hwdep ioctl, queued control events, and no underrun when playback substream is absent.
