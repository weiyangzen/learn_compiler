# Research: sources/linux/sound/firewire/fireface/ff-pcm.c

## Purpose

Implements ALSA PCM operations for RME Fireface devices with model-specific channel counts and rate-dependent multiplier modes.

## Important APIs and Data Structures

Important functions include `snd_ff_create_pcm_devices()`, `pcm_open()`, `pcm_hw_params()`, prepare/trigger/pointer/ack callbacks, `limit_channels_and_rates()`, and rate/channel hardware rules. It consumes `struct snd_ff_spec` channel arrays and `snd_ff_stream_get_multiplier_mode()`.

## Control Flow

Open takes the stream lock, initializes S32 hardware constraints, reads current clock through the selected protocol, and narrows rate/period/buffer constraints for external clocks or existing reservations. hw_params reserves duplex streams and increments the substream counter. Prepare starts the stream domain for the runtime rate.

## Dependencies

Depends on Fireface stream helpers, AMDTP Fireface constraints, ALSA PCM core, and protocol `get_clock()` callbacks.

## Integration Points

Connects ALSA PCM lifecycle to `ff-stream.c` and the selected protocol implementation. It shares `substreams_counter` with stream stop logic and uses AMDTP domain pointer/ack helpers.

## Risks

The channel/rate matrix depends on both `amdtp_rate_table` and spec channel arrays. Non-internal clocks with unsupported rates return `-EIO`. Counter imbalance on prepare/reserve errors would break stop/free semantics.

## Test and Build Signals

Signals include valid hw_params for FF400/FF800/UFX/UCX/802 channel modes, rate locking under external clock, successful duplex prepare/trigger, and correct PCM pointer advancement.
