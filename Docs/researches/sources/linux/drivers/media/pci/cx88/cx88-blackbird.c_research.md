# Research: sources/linux/drivers/media/pci/cx88/cx88-blackbird.c

## Purpose

This file implements support for cx2388x boards that include a cx23416 MPEG encoder using the Blackbird reference design. It loads and initializes encoder firmware, communicates with the encoder mailbox API through the cx2388x host port, registers a V4L2 MPEG capture device, and streams encoded MPEG data through the shared cx8802 DMA engine.

## Important APIs/Data Structures

- Blackbird/ivtv-style enums and command constants describe capture type, stream port, frame rate, picture masks, VBI modes, DMA status, and firmware API commands.
- `host_setup()`, `memory_write()`, `memory_read()`, `register_write()`, and `register_read()` implement low-level host-port access to encoder memory and registers.
- `blackbird_mbox_func()`, `blackbird_api_cmd()`, and `blackbird_find_mailbox()` implement the cx23416 mailbox protocol.
- `blackbird_load_firmware()`, `blackbird_initialize_codec()`, `blackbird_codec_settings()`, `blackbird_start_codec()`, and `blackbird_stop_codec()` manage firmware and encoder state.
- `blackbird_qops` defines videobuf2 queue callbacks for MPEG buffers, using shared cx8802 buffer prepare/queue/DMA helpers.
- `mpeg_fops`, `mpeg_ioctl_ops`, and `cx8802_mpeg_template` expose the V4L2 MPEG capture node.
- `cx8802_blackbird_driver` registers as a cx8802 mini-driver for `CX88_MPEG_BLACKBIRD`.

## Control Flow

- Module init registers the Blackbird mini-driver with the cx8802 framework. Probe runs only for boards whose core board definition advertises Blackbird MPEG capability.
- Probe initializes cx2341x control handling, creates the MPEG V4L2 node, and wires the node to the cx8802 MPEG queue.
- Streaming starts in `start_streaming()`: the mini-driver acquires cx8802 hardware ownership, initializes firmware/codec state, starts the encoder, and launches cx8802 DMA on the first queued buffer.
- Buffer callbacks prepare RISC programs, enqueue buffers onto `dev->mpegq`, and free coherent RISC memory when buffers finish.
- V4L2 ioctls report MPEG format, bound frame size to current video norm, update `core->width`, `core->height`, and `core->field`, program cx88 scaling, and forward encoder frame-size settings to the cx23416.
- Frequency, input, tuner, and standard ioctls call shared cx88 helpers and reinitialize or restart the encoder when live streaming requires it.
- Streaming stop cancels cx8802 buffers, stops the encoder, releases hardware ownership, and returns active buffers with error state.

## Dependencies

- Local dependency: `cx88.h` provides core, cx8802, DMA queue, register, board, and helper interfaces.
- Kernel dependencies include module/init, firmware loading, filesystem/device support, delays, and slab allocation.
- Media dependencies include V4L2 common/ioctl/event APIs and the `cx2341x` encoder-control interface.
- Runtime firmware dependency is the fixed-size Blackbird firmware image expected by `blackbird_load_firmware()`.
- Shared cx8802 MPEG support is required by Kconfig through `VIDEO_CX88_MPEG`.

## Integration Points

- The file integrates with the cx8802 mini-driver framework via acquire/release callbacks and `cx8802_register_driver()`.
- It shares the cx88 core with analog video code for board input selection, tuner frequency, TV standard, scaling, subdevice calls, and control locking.
- V4L2 userspace integrates through a video capture node supporting read, mmap, poll, streaming ioctls, and MPEG pixel format.
- cx2341x controls integrate encoder settings with V4L2 control handlers and event subscription.
- On HVR1300-class hardware, acquire/release callbacks manipulate GPIOs so the bus is switched between the cx23416 encoder and DVB demodulator.

## Risks

- Firmware loading and mailbox discovery are fragile: wrong firmware size, failed mailbox search, or command timeout prevents all MPEG capture.
- Hardware ownership is shared with DVB on some boards. GPIO bus switching must match the active mini-driver or the encoder/demodulator can become unreachable.
- Format changes while queues are busy are rejected, but frequency and input changes during streaming involve stopping and restarting the encoder; missed error handling can leave the codec in a half-running state.
- Buffer failure paths must return queued buffers with the correct vb2 state and release cx8802 ownership, or future streaming attempts may hang.
- The file mixes low-level register protocol and V4L2 policy. Small command-order changes can affect firmware behavior in ways not caught by compilation.

## Test/Build Signals

- Build signal: `CONFIG_VIDEO_CX88_BLACKBIRD` with `CONFIG_VIDEO_CX88_MPEG` should compile this file and link cx2341x, V4L2, and cx8802 symbols.
- Probe signal: supported Blackbird boards should create an MPEG V4L2 capture node with `V4L2_PIX_FMT_MPEG`.
- Firmware signal: successful firmware request, mailbox discovery, and encoder initialization are prerequisites before streaming.
- Runtime signal: `VIDIOC_STREAMON`, buffer dequeue, frequency changes, input changes, and `VIDIOC_LOG_STATUS` exercise the main paths.
- Failure signal: `-ENODEV`, `-EINVAL`, or firmware/mailbox errors during stream start identify missing hardware ownership, unsupported board setup, or encoder initialization failure.
