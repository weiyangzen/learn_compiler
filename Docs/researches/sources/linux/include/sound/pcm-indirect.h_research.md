# Research: sources/linux/include/sound/pcm-indirect.h

## Purpose
This header provides inline helper logic for PCM devices that transfer audio through an intermediate software buffer and a separate hardware ring buffer.

## Important APIs/Data Structures
`struct snd_pcm_indirect` tracks hardware buffer size, queue size, hardware data/io offsets, hardware-ready bytes, software buffer size, software data/io offsets, software-ready bytes, and last application pointer. `snd_pcm_indirect_copy_t` is the driver-supplied copy callback type. Helpers are `snd_pcm_indirect_playback_transfer`, `snd_pcm_indirect_playback_pointer`, `snd_pcm_indirect_capture_transfer`, and `snd_pcm_indirect_capture_pointer`.

## Control Flow
Playback ack/transfer observes application pointer movement, adds newly available bytes to `sw_ready`, and copies chunks into the hardware ring until the queue is full or software data is exhausted. Playback pointer updates hardware consumption and may call the substream `ack` callback. Capture pointer records newly captured bytes, then capture transfer copies from hardware ring into the software buffer as user space consumes data.

## Dependencies
The header includes `sound/pcm.h` for PCM runtime, frame/byte conversion helpers, substream callbacks, and XRUN constants.

## Integration Points
Drivers with non-standard DMA engines or small hardware FIFOs can use these helpers instead of open-coding ring-buffer synchronization between ALSA's software buffer and device-specific hardware buffers.

## Risks
All counters are byte-based while ALSA users see frames, so frame alignment and conversion must be correct. Pointer wrap handling depends on accurate buffer sizes. Negative application-pointer deltas signal XRUN conditions. The copy callback must handle wrap-limited chunks exactly as requested.

## Test/Build Signals
Build signals are drivers including the helper. Runtime signals include correct playback/capture pointer reporting, no false XRUNs under wraparound, correct ack handling, and clean behavior with different period and queue sizes.
