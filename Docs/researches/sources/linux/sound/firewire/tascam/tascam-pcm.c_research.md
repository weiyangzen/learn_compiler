# Research: sources/linux/sound/firewire/tascam/tascam-pcm.c

## Purpose
This file implements ALSA PCM support for TASCAM FireWire devices using fixed model-derived channel counts and the TASCAM duplex stream layer.

## Important APIs/Data Structures
The exported API is `snd_tscm_create_pcm_devices()`. It uses `struct snd_tscm`, model channel fields in `struct snd_tscm_spec`, ALSA `struct snd_pcm_ops`, and TASCAM AMDTP constraints.

## Control Flow
Open locks the stream, initializes S32 format, fixed channel count, and supported rates, then clamps rate and period/buffer sizes when externally clocked or already reserved. `hw_params()` reserves duplex streams and increments `substreams_counter`. `prepare()` starts duplex streaming for the runtime rate and primes the matching AMDTP stream. Trigger, pointer, and ack delegate to AMDTP stream/domain helpers. `hw_free()` decrements active count and stops streams when the last user is gone.

## Dependencies
The file depends on ALSA PCM core, Tascam stream/clock helpers, AMDTP TASCAM constraints, and synchronization fields from `struct snd_tscm`.

## Integration Points
`tascam.c` creates the PCM device after stream initialization. `tascam-stream.c` handles actual resource/session setup. `amdtp-tascam.c` implements payload transfer for the streams used here.

## Risks
When clamping to current parameters, period and buffer sizes are constrained even if domain values are zero, unlike some related drivers that guard this case. Fixed channel counts depend entirely on model specs and ADAT/S/PDIF flags. Shared `substreams_counter` must stay balanced across ALSA states.

## Test/Build Signals
No local tests exist. Runtime validation includes PCM enumeration with exact channel counts per model, supported 44.1/48/88.2/96 kHz rates, external-clock clamping, and stable duplex start/stop.
