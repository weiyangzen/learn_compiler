# Research: sources/linux/sound/firewire/bebob/bebob_pcm.c

## Purpose
This file creates the BeBoB ALSA PCM device and implements PCM constraints and callbacks for duplex AMDTP streaming.

## Important APIs/Data Structures
Hardware rules `hw_rule_rate()` and `hw_rule_channels()` bind valid rates and channel counts from stream formation tables. `pcm_init_hw_params()` selects capture TX or playback RX stream and applies AM824 constraints. Capture/playback ops map ALSA callbacks to BeBoB stream and AMDTP domain helpers.

## Control Flow
Open takes the stream lock, initializes constraints, reads clock source, and may restrict the rate/period/buffer to the current running configuration. `hw_params` reserves duplex resources and increments `substreams_counter`. Prepare starts duplex streaming and prepares the chosen AMDTP stream. Trigger attaches or detaches the PCM substream. `hw_free` decrements the counter and stops streams when no users remain.

## Dependencies
The file depends on ALSA PCM core, BeBoB stream lifecycle, BeBoB rate/clock specs, AM824 constraints, and `amdtp_domain` PCM pointer/ack APIs.

## Integration Points
It is the main bridge from user-space PCM operations into BeBoB stream reservation and startup. It shares stream lifetime with MIDI through `substreams_counter`.

## Risks
Clock-source handling limits rates when using external sync; incorrect classification would allow impossible sample-rate changes. Formation tables must be accurate or hardware constraints will advertise invalid channel/rate combinations.

## Test/Build Signals
Runtime signals include one duplex PCM device, correct `aplay`/`arecord` constraints per sample rate, successful prepare/trigger/pointer progression, and resource release after `hw_free`.
