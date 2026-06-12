# Research: sources/linux/drivers/media/usb/airspy/airspy.c

## Purpose
This file implements the AirSpy USB SDR V4L2 driver. It exposes the device as a `VFL_TYPE_SDR` node, controls RF/ADC tuning and gain through AirSpy vendor commands, and streams raw 12-bit little-endian SDR samples from USB bulk endpoint `0x81` into videobuf2 buffers.

## Important APIs/data structures
Key structures are `struct airspy`, which owns USB, V4L2, vb2, URB, control, and current tuner state, and `struct airspy_frame_buf`, the vb2-backed queued buffer. The V4L2 API surface is `airspy_ioctl_ops`, `airspy_fops`, `airspy_template`, and V4L2 controls for LNA, mixer, and IF gain. The USB command ABI is encoded by `CMD_*` constants and `airspy_ctrl_msg()`.

## Control flow
`airspy_probe()` allocates state, detects board/version via control messages, initializes vb2, V4L2 controls, and registers the SDR video node. `airspy_start_streaming()` allocates coherent bulk buffers and URBs, submits them, then enables receiver mode. `airspy_urb_complete()` copies USB payloads to queued vb2 buffers, timestamps them, marks them done, and resubmits the URB. Stop/disconnect paths disable receiver mode, kill/free URBs, return queued buffers, and release V4L2 state.

## Dependencies
The file depends on Linux USB core, V4L2 device/ioctl/control/event APIs, and videobuf2 vmalloc memory operations.

## Integration points
It integrates with USB via `module_usb_driver()`, with V4L2 via video-device registration, and with userspace SDR applications through `V4L2_BUF_TYPE_SDR_CAPTURE`.

## Risks
URB completion runs in atomic context, so buffer handling must remain fast and lock-safe. Streaming start has several staged allocations and must unwind exactly. Control messages reuse a shared buffer and rely on command direction classification. Dropped samples occur when userspace does not keep vb2 buffers queued.

## Test/build signals
Build coverage comes from compiling the AirSpy driver with media USB/V4L2/videobuf2 enabled. Runtime signals include successful board ID and firmware version logs, creation of an SDR video node, working `VIDIOC_ENUM_FMT`, `VIDIOC_S_FREQUENCY`, gain controls, and sustained streaming without repeated "video buffer is full" notices.
