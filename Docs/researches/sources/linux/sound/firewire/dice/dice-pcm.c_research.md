# Research: sources/linux/sound/firewire/dice/dice-pcm.c

## Purpose
This file creates DICE ALSA PCM devices and implements PCM constraints and callbacks for up to two duplex AM824 stream pairs.

## Important APIs/Data Structures
Hardware rules `dice_rate_constraint()` and `dice_channels_constraint()` bind rate and channel counts using `tx_pcm_chs`/`rx_pcm_chs`. `init_hw_info()` selects TX for capture and RX for playback, applies constraints, and adds AM824 hardware limits.

## Control Flow
Open takes the stream lock, initializes constraints, reads clock source, and restricts rate/period/buffer when externally clocked or already reserved. `hw_params` adjusts high-rate dual-wire period sizes when needed, reserves duplex streams, and increments `substreams_counter`. Prepare starts the duplex domain and prepares the stream. Trigger attaches/detaches PCM. Pointer and ack delegate to the AMDTP domain.

## Dependencies
The file depends on ALSA PCM APIs, DICE stream lifecycle, DICE transactions for clock/rate, AM824 helpers, and `amdtp_domain`.

## Integration Points
PCM devices are created from format detector output. The code shares stream lifetime with DICE MIDI via `substreams_counter`.

## Risks
`capture_prepare()` returns 0 even if start failed, which is a notable behavioral risk. High-rate dual-wire adjustment must remain aligned with `dice-stream.c` resource configuration.

## Test/Build Signals
Runtime signals include per-device PCM creation, correct constraints per stream/rate mode, successful duplex start, pointer movement, and clean resource release after `hw_free`.
