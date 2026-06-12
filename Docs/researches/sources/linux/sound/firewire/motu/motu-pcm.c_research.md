# Research: sources/linux/sound/firewire/motu/motu-pcm.c

## Purpose
This file exposes the MOTU FireWire devices as an ALSA PCM device. It translates ALSA PCM open, hardware-parameter, prepare, trigger, pointer, and ack operations into the shared MOTU duplex streaming layer.

## Important APIs/Data Structures
The main exported API is `snd_motu_create_pcm_devices()`, which allocates one duplex PCM device with one playback and one capture substream. It relies on `struct snd_motu`, `struct snd_motu_packet_format`, `struct amdtp_stream`, and `struct amdtp_domain`. Local hardware-rule callbacks constrain `SNDRV_PCM_HW_PARAM_RATE` and `SNDRV_PCM_HW_PARAM_CHANNELS` from cached MOTU packet formats.

## Control Flow
`pcm_open()` acquires the MOTU stream lock, caches packet formats, installs hardware constraints, and, when the device is externally clocked or already reserved, clamps the rate and period/buffer sizes to the active stream configuration. `pcm_hw_params()` reserves duplex streams and increments `substreams_counter`. `prepare()` starts duplex streaming, then primes the matching AMDTP stream. `trigger()` attaches or detaches the PCM substream. `pointer()` and `ack()` delegate to the AMDTP domain. `pcm_hw_free()` decrements the active counter and stops/free resources when the last substream is gone.

## Dependencies
The implementation depends on ALSA PCM core, `pcm_params.h`, the MOTU stream/protocol helpers declared in `motu.h`, and AMDTP domain helpers for FireWire isochronous packet scheduling.

## Integration Points
It is called from MOTU probe via `snd_motu_create_pcm_devices()`. Stream setup is integrated through `snd_motu_stream_reserve_duplex()`, `snd_motu_stream_start_duplex()`, and `snd_motu_stream_stop_duplex()`. Protocol clock access is used to decide whether user-selected rates can be changed.

## Risks
Correctness depends on cached packet formats matching the device's current optical and protocol configuration. The capture prepare path returns `0` even after a failed `snd_motu_stream_start_duplex()` call, which can hide start failures. Counter changes are guarded by `motu->mutex`, but mismatched ALSA state transitions would affect resource lifetime.

## Test/Build Signals
This file builds only as part of the MOTU FireWire driver and has no in-file tests. Useful validation signals are successful module build, ALSA PCM enumeration, accepted/rejected `hw_params` combinations for all supported rates, and capture/playback start-stop across internal and external clock modes.
