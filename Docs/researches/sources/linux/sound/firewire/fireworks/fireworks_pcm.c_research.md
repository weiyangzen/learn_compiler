# Research: sources/linux/sound/firewire/fireworks/fireworks_pcm.c

## Purpose

Implements ALSA PCM operations for Fireworks devices, including rate/channel constraints for three multiplier modes and duplex AM824 stream control.

## Important APIs and Data Structures

Important functions are `snd_efw_create_pcm_devices()`, `snd_efw_get_multiplier_mode()`, `pcm_open()`, `pcm_hw_params()`, `pcm_hw_free()`, prepare/trigger/pointer/ack callbacks, and rate/channel hw rules. `freq_table[]` maps supported rates to multiplier modes.

## Control Flow

Open takes the stream lock, applies AM824 PCM constraints, limits rates from hardware info, and constrains rate/period/buffer when external clocking or existing reservations are active. hw_params reserves duplex streams and increments the substream counter. Prepare starts the domain and primes the selected stream.

## Dependencies

Depends on ALSA PCM, Fireworks stream/command helpers, and AM824 constraints/pointer/ack helpers.

## Integration Points

This file connects ALSA PCM clients to `fireworks_stream.c`, while using `fireworks_command.c` clock queries to keep PCM parameters consistent with firmware state.

## Risks

Some hardware has digital-channel restrictions not fully represented beyond the mode channel counts. The multiplier calculation is compact and depends on `freq_table` ordering. Missing mutex coverage in prepare relies on stream-level safety from callers and shared state.

## Test and Build Signals

Signals include hw_params negotiation for all supported rates, channel counts matching hardware info, external-clock rate locking, successful capture/playback trigger, and stable pointer/ack behavior.
