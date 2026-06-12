# Research: sources/linux/drivers/media/pci/saa7164/saa7164-encoder.c

## Purpose
This file implements the V4L2 MPEG encoder device for SAA7164 analog capture ports. It exposes tuner/input/std/frequency controls, MPEG controls, read/poll file operations, and firmware state transitions needed to capture MPEG-2 program or transport streams.

## Important APIs/data structures
- `saa7164_encoder_register()` creates V4L2 controls, applies defaults, allocates a `video_device`, and registers a video node.
- `saa7164_encoder_unregister()` unregisters the video node and frees the control handler.
- `saa7164_encoder_start_streaming()` allocates DMA/user buffers, configures encoder firmware, programs buffer tables, and transitions acquire/pause/run.
- `saa7164_encoder_stop_streaming()` transitions pause/acquire/stop, resets queues, and frees buffers.
- `fops_read()` and `fops_poll()` lazily start streaming on first reader and serve data from `list_buf_used`.
- Shared V4L2 helpers `saa7164_s_std()`, `saa7164_s_input()`, and `saa7164_s_frequency()` are also reused by VBI.

## Control flow
Registration seeds NTSC defaults, composite input, MPEG-2 format, minimum tuner frequency, and V4L2 controls for picture, audio, bitrate, stream type, aspect, GOP, B-frames, and peak bitrate. User `read()` or input-ready `poll()` starts streaming once per port by initializing DIF/audio, allocating buffers according to PS or TS stream type, pushing cached encoder parameters to firmware, and starting the DMA state machine. IRQ work in `saa7164-core.c` copies completed hardware buffers to user buffers and wakes `wait_read`. Reads copy user-buffer contents to userspace and recycle completed buffers to the free list.

## Dependencies
The file depends on V4L2 core, control, event, tuner, and file-operation APIs. It relies on `saa7164-api.c` for DIF setup, video standard, encoder settings, user controls, audio mute/volume/std/detection, videomux, aspect ratio, and firmware state transitions. It uses buffer helpers declared in `saa7164.h` and paired TS frontend tuner ops for analog frequency changes.

## Integration points
`saa7164-core.c` registers encoder ports based on the board table and dispatches encoder IRQs to the deferred worker that fills the read queue. `saa7164-vbi.c` calls the encoder std/input/tuner/frequency helpers on `enc_port`, so encoder state drives VBI tuning and format choices. The paired TS port DVB frontend provides analog tuner programming.

## Risks
`saa7164_encoder_buffers_alloc()` failure is not checked by `saa7164_encoder_start_streaming()`, so later setup may run with incomplete queues. Runtime control changes mostly update cached parameters and may not affect hardware until stream restart or explicit API calls. `fops_poll()` checks `list_buf_used` without holding `dmaqueue_lock`. The code sleeps 200 ms after starting capture in read/poll paths, adding latency and making timing-sensitive tests noisy. PS/TS verifier diagnostics can be expensive with CRC and guard checking enabled.

## Test/build signals
Build requires V4L2 controls and the SAA7164 core. Runtime success includes `registered device videoN [mpeg]`, working `VIDIOC_QUERYCAP`, MPEG format enumeration, control creation without `hdl->error`, successful read/poll producing MPEG data, and no transition failures. Useful tests include switching stream type before reading, changing input/frequency, nonblocking read behavior, last-reader close stopping hardware, and unregister during idle.
