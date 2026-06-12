# Research: sources/linux/drivers/media/platform/atmel/atmel-isi.c

## Purpose
This file implements the Atmel Image Sensor Interface V4L2 capture driver. It bridges one parallel or BT.656 camera subdevice to one video capture node, configures ISI geometry and bus polarity, and uses DMA frame descriptors to deliver captured frames through videobuf2.

## Important APIs/data structures
`struct atmel_isi` is the central object: it stores registers, clock, IRQ, runtime PM state, async notifier, remote graph entity, V4L2 video device, vb2 queue, selected format, supported formats, DMA descriptor pool, active buffer, and locks. `struct fbd` is the hardware frame buffer descriptor; `struct isi_dma_desc` wraps descriptors in an available list; `struct frame_buffer` wraps `vb2_v4l2_buffer`. `struct isi_format` maps V4L2 fourcc values to media bus codes, bytes per pixel, and ISI swap/grayscale configuration.

Key APIs are V4L2 ioctl operations in `isi_ioctl_ops`, file operations in `isi_fops`, vb2 callbacks in `isi_video_qops`, async notifier callbacks in `isi_graph_notify_ops`, and runtime PM callbacks in `atmel_isi_dev_pm_ops`.

## Control flow
Probe allocates the driver state, parses the OF endpoint into platform bus flags, registers a V4L2 device, allocates a video device, initializes the vb2 DMA-contig queue, allocates a coherent array of frame descriptors, maps registers, requests the IRQ, initializes the async graph notifier, and enables runtime PM. When the remote subdevice binds and notifier completion runs, the driver discovers subdevice media bus formats, configures bus parameters, sets a default format, and registers the video node.

Open powers the remote subdevice for the first file handle and revalidates the active format. `VIDIOC_S_FMT` calls into the remote subdevice pad format path and updates local pixel format state. Streaming resumes runtime PM, starts the remote subdevice, resets ISI, configures geometry, arms DMA for the active buffer, enables interrupts, and enables the ISI. The IRQ completes the current buffer on codec or preview transfer done and programs the next descriptor. Stop disables the remote stream, returns pending buffers, waits for codec-path completion if needed, disables interrupts and hardware, and drops runtime PM.

## Dependencies
The driver depends on platform devices, OF graph/fwnode endpoint parsing, runtime PM, clocks, interrupts, V4L2 core, V4L2 async subdevices, V4L2 fwnode helpers, media bus formats, and videobuf2 DMA-contig memory operations. It includes local register definitions from `atmel-isi.h`.

## Integration points
The OF compatible is `atmel,at91sam9g45-isi`. The local endpoint supplies bus width and sync polarity flags. The remote sensor subdevice is located through the graph endpoint and linked with the async notifier. User space sees one video node with capture, streaming, read, mmap, dmabuf, format enumeration, input, stream parameter, frame-size, and frame-interval ioctls.

## Risks
Reset and disable completion depend on an active pixel clock from the camera, so absent or misconfigured sensors can cause timeouts. DMA descriptor availability is capped at `VIDEO_MAX_FRAME`; each vb2 buffer needs a descriptor. The preview versus codec path selection depends on selected fourcc and changes which DMA channel and interrupts are used. Format enumeration filters duplicate fourcc entries, so swap-mode details are hidden from userspace. Error handling around async bind/unbind and runtime PM must keep the video node, subdevice power, and buffer queue consistent.

## Test/build signals
Build requires `CONFIG_VIDEO_ATMEL_ISI` and the selected vb2/fwnode dependencies. Runtime success signals include async subdevice bind, "Device registered as" debug output, valid format enumeration based on the sensor, successful `VIDIOC_STREAMON`, monotonically increasing buffer sequence numbers, and no reset/disable timeout messages during stream start/stop.
