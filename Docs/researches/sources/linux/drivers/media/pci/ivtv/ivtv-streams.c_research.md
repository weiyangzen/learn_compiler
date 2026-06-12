# Research: sources/linux/drivers/media/pci/ivtv/ivtv-streams.c

## Purpose
Initializes, registers, starts, stops, and cleans up ivtv V4L2 streams for encoder, decoder, radio, VBI, PCM, YUV, and passthrough modes.

## Important APIs/Data Structures
Public functions include `ivtv_streams_setup`, `ivtv_streams_register`, `ivtv_streams_cleanup`, `ivtv_start_v4l2_encode_stream`, `ivtv_stop_v4l2_encode_stream`, `ivtv_start_v4l2_decode_stream`, `ivtv_stop_v4l2_decode_stream`, `ivtv_stop_all_captures`, and `ivtv_passthrough_mode`. Key data includes `ivtv_stream_info`, V4L2 file operation tables, `struct ivtv_stream`, stream queues, capture/decoding atomics, and firmware mailbox commands.

## Control Flow
Setup prepares each supported video device, initializes queue state, and allocates stream buffers. Registration assigns minors and capabilities. Encoder start programs DMA block size, VBI config, controls, subdevice streaming, IRQ masks, and firmware capture. Decode start initializes decoder source, DMA size, event notification, and playback. Stop paths send firmware stop commands, wait for EOS or buffer drain when needed, mask interrupts, delete DMA timers, clear flags, flush queues, and wake waiters.

## Dependencies
Depends on fileops, queue, mailbox, ioctl, IRQ, YUV, cards, firmware, V4L2 events, and cx2341x controls.

## Integration Points
Driver probe uses setup/register; removal uses cleanup. Fileops and ioctl start/stop streams through these APIs. IRQ processing relies on stream flags and queues initialized here.

## Risks
Stream state spans firmware, subdevices, IRQ masks, queues, and atomics. Partial failure during setup must unwind all streams. Passthrough mode couples encoder YUV and decoder YUV state.

## Test/Build Signals
Runtime signals include all expected `/dev/video*`, `/dev/radio*`, and VBI nodes registering; capture/decode start-stop without leaked busy flags; EOS behavior; and passthrough enable/disable.
