# Research: sources/linux/sound/firewire/motu/motu.h

## Purpose
This header defines the shared MOTU driver contract: device state, packet formats, model specs, clock/protocol enums, and declarations tying together transaction, stream, PCM, MIDI, proc, hwdep, and parser code.

## Important APIs/Data Structures
Core structures are `struct snd_motu`, `struct snd_motu_packet_format`, `struct amdtp_motu_cache`, and `struct snd_motu_spec`. Important enums include spec flags, clock sources, and protocol versions. The header declares all exported MOTU helper functions and provides inline dispatchers that route clock and packet-format operations to v1, v2, or v3 implementations.

## Control Flow
Most control flow is declarative. The inline `snd_motu_protocol_*` helpers inspect `motu->spec->protocol_version` and call the matching protocol file. Unknown protocol versions return `-ENXIO`, giving callers a uniform failure path.

## Dependencies
The header includes Linux device, FireWire, module, mutex, compat, and signal headers; ALSA control/core/PCM/info/rawmidi/firewire/hwdep headers; and local FireWire library, AMDTP stream, and isochronous resource headers.

## Integration Points
Every MOTU source file in this subset includes this header. It is the ABI between probe/model identification, protocol implementations, PCM constraints, stream resource management, transaction notification, and DSP message parsing.

## Risks
`struct snd_motu` is broad shared mutable state, so locking discipline must be maintained by callers. The inline dispatchers assume protocol version is initialized correctly in each spec. Packet-format fields are compact `unsigned char` values, so additions must stay within expected channel/chunk ranges.

## Test/Build Signals
There are no direct tests. Build validation comes from compiling all MOTU objects against the declarations. Runtime signals are absence of unresolved symbols, correct protocol dispatch per model, and stable stream/PCM behavior under bus reset and concurrent userspace lock operations.
