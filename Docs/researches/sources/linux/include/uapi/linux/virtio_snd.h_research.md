# Research: sources/linux/include/uapi/linux/virtio_snd.h

## Purpose
Defines the virtio sound device ABI for jacks, PCM streams, channel maps, controls, events, and command/response messages.

## Important APIs/data structures
It exports configuration counters, command/status/event enums, common headers, query/info structs, jack info/remap, PCM stream info and set-params/xfer/status structs, channel-map definitions, and control metadata/value/event structs.

## Control flow
A driver reads counts from config, queries jack/PCM/chmap/control info, configures PCM parameters, starts/stops/prepares/releases streams, exchanges PCM transfer/status messages, handles jack/control events, and reads or writes mixer/control values.

## Dependencies
It includes `linux/virtio_types.h` for virtio-endian integer fields.

## Integration points
Integrates with ALSA, guest audio routing, VMM audio backends, jack detection, mixer controls, and channel layout reporting.

## Risks
PCM format/rate/channel bitmasks and buffer period fields are compatibility-sensitive. Control value unions must match control type. Event loss affects audio state consistency.

## Test/build signals
Signals include ALSA device enumeration, playback/capture smoke tests, parameter negotiation, stream start/stop cycles, jack events, channel-map queries, and mixer control read/write tests.
