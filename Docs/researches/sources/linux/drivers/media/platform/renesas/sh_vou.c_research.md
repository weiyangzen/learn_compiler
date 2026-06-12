# Research: sources/linux/drivers/media/platform/renesas/sh_vou.c

## Purpose
This file is a complete SuperH Video Output Unit V4L2 output driver. It drives analog video output through VOU registers, a vb2 output queue, platform data, and an attached I2C encoder subdevice.

## Important APIs/data structures
`struct sh_vou_device` holds V4L2/video device state, platform data, MMIO base, active pixel format, compose rectangle, vb2 queue, active buffer, standard, and locks. `struct sh_vou_fmt` describes supported NV12, NV16, RGB24, RGB565, and RGB565X formats. The driver exposes V4L2 ioctls for output formats, selection/compose, analog output, standards, streaming, and status logging.

## Control flow
Probe validates platform data, maps MMIO, requests IRQ, registers a V4L2 device, initializes vb2, creates an I2C encoder subdevice, initializes hardware, and registers the video node. On first open it powers and initializes hardware; on last close it disables output and runtime PM. Streaming starts the encoder, primes two buffers into mirrored register sides A/B, enables VSYNC/end-of-frame interrupts, and starts VOU. The ISR acknowledges frame interrupts, completes the previous active buffer, and schedules the next or recycles the only remaining buffer.

## Dependencies
The driver depends on platform data from `<media/drv-intf/sh_vou.h>`, V4L2 device/subdev/ioctl helpers, vb2 DMA-contig memory, runtime PM, I2C board info, and platform IRQ/MMIO resources.

## Integration points
It calls the encoder subdevice for `s_stream`, `s_std_output`, pad `set_fmt`, and pad `set_selection`. Geometry configuration programs VOU registers according to the negotiated encoder size and NTSC/PAL timing.

## Risks
The code assumes platform-data based probing and an available I2C encoder. Streaming requires at least two buffers and uses old analog timing constants; timing mistakes can produce unstable output. Stop waits with a fixed sleep instead of precise completion. Error paths around hardware init and subdevice creation need platform testing.

## Test/build signals
Build signal is inclusion of the Renesas media platform driver. Runtime signals include video node registration, successful encoder subdevice creation, `VIDIOC_S_STD`, `VIDIOC_S_SELECTION`, and stable buffer completion under interrupt load.
