# Research: sources/linux/drivers/media/platform/synopsys/hdmirx/snps_hdmirx.c

## Purpose
This file implements the main Synopsys DesignWare HDMI receiver driver for Rockchip RK3588-style integration. It exposes an HDMI input as a V4L2 multi-planar capture video device, manages EDID and HPD, detects signal/timing changes, configures HDMI PHY/controller/DMA blocks, services HDMI and DMA interrupts, integrates CEC, and handles system suspend/resume.

## Important APIs/Data Structures
`struct snps_hdmirx_dev` is the central device state. It owns the V4L2 device, control handler, video stream, CEC adapter wrapper, GPIO hotplug detector, reset and clock arrays, GRF regmaps, completions for PHY and packet events, delayed work items, current timings, EDID cache, format state, and IRQ numbers.

`struct hdmirx_stream` wraps the `video_device`, `vb2_queue`, active/queued buffers, current mplane format, format info, locks, waitqueue, sequence number, and DMA interrupt state. `struct hdmirx_buffer` stores a vb2 buffer plus per-plane DMA addresses.

The V4L2 surface includes capture ioctls for querycap, input enumeration, EDID get/set, DV timings query/set/get/enumeration, mplane format get/set/enumeration, stream parameters, event subscription, and vb2 buffer operations. The driver uses controls for RX power-present, RGB range, and content type.

## Control Flow
Probe allocates state, restricts DMA addressing to 32 bits, parses firmware resources, requests HDMI/DMA/5V IRQs, maps MMIO, initializes locks/completions/work, enables clocks and resets, performs controller sanity initialization, registers the V4L2 device and video node, registers CEC, optionally loads default EDID, enables IRQs, and creates debugfs infoframe support.

Hotplug starts at the 5V GPIO IRQ, which schedules `hdmirx_delayed_work_hotplug()`. That work updates the power-present control, performs plugout cleanup, and if a source is present runs plugin initialization: controller/SCDC setup, power-provided advertisement, PHY configuration, and HDMI interrupt setup. Signal-change interrupts schedule resolution-change work, which reinitializes the receiver, waits for signal lock and AVI infoframe reception, updates pixel format/color depth/timings, configures DMA storage, and re-enables interrupts.

Streaming uses vb2. Queue setup derives plane sizes from `stream->pixm`. Buffers are queued with contiguous DMA addresses, including derived chroma addresses for single-memory-plane formats. `hdmirx_start_streaming()` picks the first buffer, programs DMA address registers, configures line-flag and DMA interrupts, and enables DMA. DMA idle and line-flag handlers rotate current/next buffers, fill payload and metadata, filter initial frames, and complete vb2 buffers.

## Dependencies
The file depends on V4L2 core, controls, events, DV timings helpers, vb2 DMA-contig, CEC, HDMI infoframe helpers, GPIO descriptors, Rockchip GRF syscon regmaps, reset and clock frameworks, reserved-memory handling, debugfs, workqueues, and the register definitions in `snps_hdmirx.h`. It calls CEC helpers declared in `snps_hdmirx_cec.h`.

## Integration Points
Userspace interacts through a V4L2 capture node, EDID ioctls, V4L2 events, controls, and vb2 streaming. Firmware must provide HDMI, DMA, and CEC IRQs, an HPD GPIO, `rockchip,grf` and `rockchip,vo1-grf` syscon phandles, clocks, resets, and optional reserved memory. CEC is registered as a related adapter and receives physical address updates from EDID writes. Debugfs exposes AVI infoframe data.

## Risks
The implementation has complex concurrency among IRQ handlers, delayed work, vb2 streaming, HPD changes, and suspend/resume. The `work_lock`, `stream_lock`, `vbq_lock`, and `rst_lock` boundaries are critical. Bad EDID/HPD sequencing can leave hardware in a bad state, which the code explicitly warns about. DMA address handling assumes a 32-bit physical address window and contiguous buffers.

The sampled source contains duplicate statements and malformed-looking duplicate lines such as repeated `default:`, repeated `hdmirx_set_fmt()`, repeated `stream->next_buf = NULL`, and a duplicated `if (!hdmirx_dev->plugged)` line. These are build-risk signals in this snapshot. Runtime risks include timeout paths for PHY register operations, timer base lock, signal lock, and AVI packet reception, plus the documented dependency on open-source TF-A interrupt routing.

## Test/Build Signals
Build coverage should include the main driver, the CEC companion object, and both default-EDID configurations. Runtime tests should cover probe on RK3588-compatible DT, HPD insert/remove, EDID load and readback, CEC adapter registration, DV timing query/set, format changes for RGB/YUV420/YUV422/YUV444, vb2 stream on/off, DMA IRQ buffer completion, suspend/resume with EDID restore, and debugfs AVI infoframe reads.
