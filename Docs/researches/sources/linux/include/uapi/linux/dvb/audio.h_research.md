# Research: sources/linux/include/uapi/linux/dvb/audio.h

## Purpose
This header defines the deprecated DVB MPEG-TS audio decoder ioctl API. It remains a userspace compatibility contract for older full-featured DVB devices and applications.

## Important APIs/data structures
The core enums select stream source (`AUDIO_SOURCE_DEMUX` or memory), playback state, and channel output mode. `audio_mixer_t` carries left and right volume. `audio_status_t` reports AV sync, mute state, playback state, source, channel selection, bypass mode, and mixer state. Capability bits describe audio formats such as DTS, LPCM, MPEG layers, AAC, OGG, SDDS, and AC3.

Ioctls include stop, play, pause, continue, source select, mute, AV sync, bypass, channel select, status query, capabilities, buffer clear, set ID, set mixer, stream type, and bilingual channel select.

## Control flow
Applications configure source, mute, sync, bypass, channel, mixer, and stream type, then control playback with play, pause, continue, or stop. Status and capability ioctls report the decoder state and supported formats.

## Dependencies
The header includes `linux/types.h` and uses ioctl macros without including `linux/ioctl.h` directly, relying on surrounding DVB headers or userspace includes to provide them.

## Integration points
It integrates with legacy DVB demux and decoder devices under `/dev/dvb/adapter*/audio*`. The API is paired with the deprecated DVB video decoder API for full-featured MPEG transport stream playback.

## Risks
The header explicitly says it is deprecated and should not be used for future drivers. Several ioctls are `_IO` commands despite passing scalar values by convention, so caller and driver expectations must match. Modern software should prefer newer media and DVB APIs when possible.

## Test/build signals
Build tests should ensure legacy typedef names and ioctl constants are still available. Device tests can query `AUDIO_GET_CAPABILITIES`, set mixer values, change mute and AV sync state, and verify `AUDIO_GET_STATUS` reflects transitions.
