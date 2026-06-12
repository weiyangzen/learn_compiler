# Research: sources/linux/drivers/media/platform/samsung/s3c-camif/camif-capture.c

## Purpose
This file implements the runtime V4L2 capture behavior for the S3C24xx/S3C64xx CAMIF driver. It owns the two video nodes, vb2 capture queues, stream start/stop, IRQ-driven buffer rotation, the CAMIF subdevice pad operations, and V4L2 controls for flips, test pattern, and color effects.

## Important APIs/Data Structures
The main data structures are `struct camif_dev`, `struct camif_vp`, `struct camif_frame`, and `struct camif_buffer` from `camif-core.h`. Public entry points exported to `camif-core.c` are `s3c_camif_irq_handler()`, `s3c_camif_register_video_node()`, `s3c_camif_unregister_video_node()`, `s3c_camif_create_subdev()`, `s3c_camif_unregister_subdev()`, and `s3c_camif_set_defaults()`. The file defines `s3c_camif_fops`, `s3c_camif_ioctl_ops`, `s3c_camif_qops`, and `s3c_camif_subdev_pad_ops`.

## Control Flow
Open powers the sensor and resumes runtime PM. Userspace negotiates capture format and buffers through V4L2 ioctls. `streamon` starts the media pipeline, validates the connected sensor format, then `start_streaming()` resets/configures hardware on the first active path or initializes only the path when the other path is running. Buffers are split into active hardware slots and pending buffers. The IRQ handler completes the previously written active buffer, installs a pending buffer into both mirror DMA slots, handles abort/last-IRQ shutdown, and applies deferred configuration updates.

## Dependencies
It depends on `camif-core.h` for state, format, and queue helpers, and `camif-regs.h` for all MMIO programming. It also uses V4L2, media controller, videobuf2 DMA-contig, runtime PM, and the sensor subdevice callbacks `s_power`, `s_stream`, and pad `get_fmt`.

## Integration Points
`camif-core.c` calls the exported registration and default setup helpers during probe. Media links connect sensor -> CAMIF subdev -> codec/preview video nodes. Register programming is delegated to `camif-regs.c`.

## Risks
Buffer queue correctness relies on `camif->slock` and two-slot hardware buffer indexing. Stop sequencing depends on a final IRQ and has a forced timeout path. Crop, scaler, and format updates are deferred with `ST_VP_CONFIG`, so missed IRQs can delay application. The s3c244x scaler limitation and FIFO overflow behavior are encoded in special cases.

## Test/Build Signals
Build coverage comes from the CAMIF object using this file with `camif-core.c` and `camif-regs.c`. Runtime signals include successful video node registration, media pipeline validation, vb2 streamon/streamoff, IRQ buffer completion, and debug register dumps via the `debug` module parameter.
