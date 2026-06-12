# Research: sources/linux/drivers/media/platform/ti/am437x/am437x-vpfe.c

## Purpose
This file implements the TI AM437x VPFE capture driver. It manages the CCDC capture block, V4L2 video-device interface, async binding to one external subdevice, format negotiation, crop/selection, analog standard handling, vb2 buffer streaming, IRQ-driven frame completion, runtime PM, and suspend/resume context save/restore.

## Important APIs/Data Structures
The driver state is `struct vpfe_device` from `am437x-vpfe.h`. It combines `video_device`, `v4l2_device`, async notifier, current subdevice/input, active format list, current V4L2 format, crop rectangle, vb2 queue, DMA buffer queue, IRQ state, CCDC state, and PM context.

The local `formats[]` table maps supported V4L2 fourcc formats to media bus codes and bus bits per pixel. `vpfe_standards[]` defines NTSC/PAL-like standard dimensions and pixel aspect. CCDC programming uses helpers such as `vpfe_ccdc_config_raw()`, `vpfe_ccdc_config_ycbcr()`, `vpfe_ccdc_setwin()`, and register access wrappers over the offsets in `am437x-vpfe_regs.h`.

V4L2 operations cover format enumeration/get/try/set, frame size enumeration, input enumeration/set, standard query/set/get, selection get/set, pixel aspect, buffer ioctls, event subscription, and a custom `VIDIOC_AM437X_CCDC_CFG` ioctl for raw CCDC parameters.

## Control Flow
Probe allocates `vpfe_device`, registers the V4L2 device, parses platform data or device tree endpoints, maps CCDC registers, requests the capture IRQ, enables runtime PM long enough to initialize defaults, allocates subdevice pointer storage, and registers an async notifier. When a subdevice binds, `vpfe_async_bound()` matches the endpoint, records supported bus codes, builds the active format list, and stores TV norms. Async completion initializes the video node, vb2 queue, current input, and default image format.

Open initializes hardware on the first file handle by configuring the default image format, resuming PM, enabling VPFE config, restoring CCDC defaults, and clearing interrupts. Release closes the CCDC and drops PM on the last file handle.

Streaming starts by attaching VPFE interrupts, configuring raw or YCbCr CCDC mode, selecting the first queued buffer, programming the SDR address, enabling CCDC, and calling `s_stream(1)` on the subdevice. The ISR handles VDINT0/VDINT1, rotates current/next buffers, handles progressive and interlaced fields, completes vb2 buffers, and signals stop completion. Stop disables CCDC, waits for final interrupt completion, detaches IRQs, calls subdevice stream-off, and returns buffers with error state.

## Dependencies
The file depends on V4L2 core, fwnode parsing, media subdevice operations, vb2 DMA-contig, PM runtime, platform MMIO/IRQ resources, pinctrl PM states, Linux usercopy for custom CCDC params, and register definitions in `am437x-vpfe_regs.h`.

## Integration Points
Device tree graph endpoints describe the external sensor/decoder and parallel bus configuration. The adjacent subdevice supplies media bus formats, frame sizes, standard operations, and stream control. Userspace interacts through a single V4L2 capture node using ordinary capture ioctls plus the AM437x CCDC configuration ioctl.

## Risks
The driver assumes one subdevice and one input, matching header constants. Buffer scheduling relies on at least one queued buffer and careful `cur_frm`/`next_frm` transitions under IRQ. Standard handling is limited to the two static entries. Device-tree parsing increments through endpoints without an explicit guard against exceeding the fixed `asd` and `sub_devs` arrays.

The sampled source contains duplicate or malformed-looking lines, including duplicated comments, duplicated declarations, and a repeated `if (f->fmt.pix.width == fse.max_width &&` line, which are strong syntax/build-risk signals in this snapshot. Runtime risks include PM reference imbalance on probe error paths and subdevice assumptions in input lookup through I2C client data.

## Test/Build Signals
Build tests should compile `CONFIG_VIDEO_AM437X_VPFE` and catch any duplicated-line syntax issues. Runtime tests should cover DT endpoint parsing, async bind/complete, first-open PM initialization, format enumeration and set/try, crop selection, custom raw CCDC ioctl, streaming with at least three buffers, progressive and interlaced IRQ paths, stream-off cleanup, and suspend/resume during streaming.
