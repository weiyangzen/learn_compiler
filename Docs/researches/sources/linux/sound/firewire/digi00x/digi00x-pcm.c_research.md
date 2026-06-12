# Research: sources/linux/sound/firewire/digi00x/digi00x-pcm.c

## Purpose

Implements the ALSA PCM interface for Digidesign Digi 002/003 devices. It exposes one capture and one playback PCM substream and maps ALSA parameter negotiation to the Digi00x duplex AMDTP stream engine.

## Important APIs and Data Structures

`snd_dg00x_create_pcm_devices()` creates the PCM device. The local callbacks include `pcm_open()`, `pcm_hw_params()`, `pcm_hw_free()`, prepare/trigger/pointer/ack callbacks, and rate/channel hardware rules. It uses `snd_dg00x_stream_rates[]`, `snd_dg00x_stream_pcm_channels[]`, `struct snd_dg00x`, `struct amdtp_domain`, and `amdtp_dot_*` helpers.

## Control Flow

`pcm_open()` takes the stream lock, installs S32 constraints, validates the current clock, and narrows rate/period/buffer constraints when an external clock or existing reservation is active. `pcm_hw_params()` reserves duplex resources and increments `substreams_counter`; prepare starts the duplex domain and primes the selected stream; trigger binds or unbinds the ALSA substream.

## Dependencies

Depends on `digi00x.h`, ALSA PCM core, Digi00x stream helpers, and the Digi00x AMDTP protocol helpers declared in the header. It relies on the shared AM824/AMDTP domain behavior for packet scheduling and PCM pointers.

## Integration Points

This file is the ALSA-facing entry point for Digi00x audio. It integrates with `digi00x-stream.c` for reservation/start/stop, with proc/hwdep lock notifications through the shared device lock, and with ALSA managed vmalloc buffers.

## Risks

Rate and channel constraints must stay aligned with the stream channel table. `substreams_counter` changes under the device mutex and errors during prepare/reserve must not leak reservations. External clock handling can reject opens with `-EBUSY` when no valid source is detected.

## Test and Build Signals

Build signals are successful compilation of `snd-digi00x`. Runtime signals include PCM open/close, hw_params negotiation at 44.1/48/88.2/96 kHz, duplex capture/playback start, external-clock constrained opens, and no xrun or pointer regressions under bus reset recovery.
