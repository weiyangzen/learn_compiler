# Research: sources/linux/drivers/media/usb/hackrf/hackrf.c

## Purpose
Implements the HackRF One USB SDR V4L2 driver. It exposes separate SDR capture and SDR output video devices, maps V4L2 tuner/modulator/frequency/control operations to HackRF vendor USB control requests, and moves IQ sample data through bulk URBs backed by videobuf2 queues.

## Important APIs/Data Structures
- `struct hackrf_dev` owns the USB interface, two `video_device` instances, RX/TX `vb2_queue`s, URB/coherent-buffer arrays, V4L2 control handlers, current ADC/DAC/RF frequencies, and state bits such as `RX_ON`, `TX_ON`, and pending-parameter bits.
- `struct hackrf_buffer` wraps `vb2_v4l2_buffer` for RX/TX queued buffer lists.
- `hackrf_ctrl_msg()` is the firmware command gateway for transceiver mode, frequency, sample rate, bandwidth, and gain commands.
- `hackrf_vb2_ops`, `hackrf_ioctl_ops`, and `hackrf_fops` bind the driver to videobuf2 and V4L2.

## Control Flow
`hackrf_probe()` allocates state, detects the board/version, initializes RX and TX vb2 queues, creates RX/TX V4L2 controls, registers a `v4l2_device`, and then registers two SDR video nodes. `hackrf_start_streaming()` enforces RX-or-TX exclusivity, allocates coherent bulk buffers and URBs, submits them, applies pending parameters, and sends `CMD_SET_TRANSCEIVER_MODE`. Bulk completion callbacks pop queued vb2 buffers, copy sample data, timestamp/sequence buffers, mark them done, and resubmit the URB. `hackrf_stop_streaming()` sends sleep mode, kills/free URBs and coherent buffers, and returns queued buffers as errors.

## Dependencies
Uses Linux USB core, V4L2 device/ioctl/control/event APIs, videobuf2-v4l2, and videobuf2-vmalloc. It depends on HackRF vendor commands and fixed bulk endpoints `0x81` for RX and `0x02` for TX.

## Integration Points
Registered through `module_usb_driver()` with USB ID `1d50:6089`. Userspace interacts via V4L2 SDR capture/output nodes, vb2 streaming/read/write operations, tuner/modulator ioctls, and RF tuner controls.

## Risks
The source copy contains duplicated `if (ret < 0)` and duplicated timestamp assignment, suggesting copied-tree quality issues. RX and TX share hardware parameter bits and cannot run simultaneously. RF amplifier control is intentionally grabbed by default because it can damage hardware. URB callbacks resubmit unconditionally after many errors, so repeated failures rely on disconnect/streamoff handling.

## Test/Build Signals
Build coverage comes from compiling the HackRF media USB driver with V4L2 SDR and vb2 support. Runtime signals are successful probe logs, two registered SDR nodes, board/version reads, `VIDIOC_QUERYCAP`, format enumeration for `V4L2_SDR_FMT_CS8`, control changes reflected in USB requests, and stable bulk streaming without buffer-full/empty notices.
