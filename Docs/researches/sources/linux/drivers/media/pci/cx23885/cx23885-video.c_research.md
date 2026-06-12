# Research: sources/linux/drivers/media/pci/cx23885/cx23885-video.c

## Purpose

This file implements analog V4L2 video capture for cx23885 boards. It registers video and VBI devices, configures analog input/audio/tuner routing, manages Video A vb2 DMA buffers, handles analog video ioctls, and processes Video A interrupts.

## Important APIs/Data Structures

- `cx23885_video_register()` and `cx23885_video_unregister()` are called by core when board port A is analog video.
- `video_fops` and `video_ioctl_ops` expose read, poll, mmap, vb2 ioctls, format/std/input/audio/tuner/frequency controls, events, and optional debug register ioctls.
- `formats[]` currently exposes packed `V4L2_PIX_FMT_YUYV`.
- `cx23885_video_qops` drives Video A vb2 queue setup, buffer preparation, queueing, streaming start, and streaming stop.
- `cx23885_video_mux()`, `cx23885_audio_mux()`, `cx23885_flatiron_read()`, `cx23885_flatiron_write()`, and `cx23885_flatiron_mux()` route video and audio through the cx25840/Flatiron hardware.
- Public helpers `cx23885_set_tvnorm()`, `cx23885_enum_input()`, `cx23885_set_input()`, `cx23885_get_input()`, and `cx23885_set_frequency()` are declared in `cx23885.h` for reuse by other cx23885 components.

## Control Flow

- Registration initializes video/VBI templates, default NTSC/YUYV/interlaced geometry, video and VBI queues, IRQ mask bit 0, optional analog tuner subdevice, default TV norm/input/audio routing, and vb2 queues.
- It registers a V4L2 video node backed by `dev->vb2_vidq`, a VBI node backed by `dev->vb2_vbiq`, and finally registers ALSA audio through `cx23885_audio_register()`.
- Video buffer preparation validates plane size, chooses field layout, builds RISC programs with top/bottom offsets based on field mode, norm, and board `force_bff`, then queueing chains buffers through RISC jump patching.
- Streaming starts by stopping Video A DMA, programming SRAM channel 1 with buffer RISC DMA address, resetting counters, enabling Video A interrupts, enabling the RISC controller, and setting FIFO/RISC bits.
- Format/std/input/frequency ioctls update driver state only when relevant queues are not busy, call V4L2 subdevices for cx25840/tuner routing, and handle special hybrid boards whose analog tuner lives in DVB frontend ops.
- `cx23885_video_irq()` validates Video A mask bits, clears status, logs opcode/sync/overflow conditions, completes video buffers on RISCI1, and delegates VBI events to `cx23885_vbi_irq()`.

## Dependencies

- Shared cx23885 core state, SRAM/RISC helpers, interrupt helpers, and GPIO helpers from `cx23885.h`/`cx23885-core.c`.
- V4L2 core, ioctl, event, subdevice, tuner, and videobuf2 DMA-SG APIs.
- `cx23885-vbi.c` for VBI format, queue ops, and VBI interrupt processing.
- `cx23885-ioctl.c` for optional advanced debug register access.
- External audio and tuner helpers declared in `cx23885.h`, including `cx23885_audio_register()` and `cx23885_tuner_callback()`.

## Integration Points

- Core calls video registration only for analog-capable board definitions and unregisters it during teardown.
- DVB setup may populate `dev->ts1.analog_fe` tuner operations used by `cx23885_set_freq_via_ops()` on hybrid boards.
- The video path calls all V4L2 subdevices for standard, pad format, tuner, routing, and status operations.
- VBI capture is registered through the same video ioctl table and shares the Video A interrupt handler.
- Flatiron audio ADC access uses the internal I2C bus exposed by `cx23885-i2c.c`.

## Risks

- Video and VBI share the Video A DMA control and interrupt mask registers, so independent stream start/stop paths must not clobber each other's bits.
- Norm, format, and field changes are blocked when queues are busy, but hybrid analog/DVB tuner state can still couple unrelated subsystems.
- RISC field order handling differs for NTSC, PAL/SECAM, sequential fields, and board `force_bff`; mistakes cause swapped fields or corrupt frames.
- `cx23885_set_freq_via_ops()` assumes a valid analog frontend for several hybrid boards and logs an error rather than failing hard if tuner ops are missing.
- Optional debug ioctls can write hardware registers when enabled.

## Test/Build Signals

- Build signal: exported functions must satisfy declarations in `cx23885.h` and `cx23885-video.h`, and ioctl ops must compile with and without `CONFIG_VIDEO_ADV_DEBUG`.
- Probe signal: analog boards should log registered video and VBI device node names plus ALSA audio registration if available.
- Capture signal: V4L2 streaming/read paths should complete YUYV buffers with monotonic timestamps and no Video A RISC opcode, sync, or FIFO overflow warnings.
- Control signal: input selection should update cx25840 routing and audio mux; tuner frequency changes should mute/unmute and tune through either V4L2 subdevices or DVB tuner ops.
