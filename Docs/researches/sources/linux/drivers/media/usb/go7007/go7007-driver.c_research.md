# Research: sources/linux/drivers/media/usb/go7007/go7007-driver.c

## Purpose

This file implements the core WIS GO7007 encoder lifecycle and video-stream parser. It loads boot and encode firmware, initializes board-specific hardware, registers V4L2/I2C/audio interfaces, starts encoder streaming, parses compressed output into vb2 buffers, reports motion-detection events, and provides allocation/default-board helpers for bus-specific drivers.

## Important APIs/Data Structures

- Exported hardware helpers: `go7007_read_interrupt()`, `go7007_read_addr()`, `go7007_boot_encoder()`, `go7007_register_encoder()`, `go7007_parse_video_stream()`, `go7007_alloc()`, and `go7007_update_board()`.
- Firmware functions use `go7007_load_encoder()`, `go7007_reset_encoder()`, `go7007_construct_fw_image()`, and `go7007_send_firmware()`.
- `struct go7007` is the central device state, including locks, wait queues, board info, active buffer, parser state, motion-detection maps, V4L2 device, I2C adapter, and hardware interface callbacks.
- Parser states such as `STATE_DATA`, `STATE_00_00_01`, `STATE_MODET_MAP`, and `STATE_UNPARSED` drive compressed-stream framing.
- `struct go7007_buffer` wraps queued vb2 buffers and carries frame offsets and motion-detection state.

## Control Flow

Bus-specific probe code allocates state with `go7007_alloc()`, which initializes locks, wait queues, defaults, board-derived dimensions, MPEG/MJPEG defaults, bitrate, frame-rate scale, and aspect ratio. Early boot can call `go7007_boot_encoder()` to load `go7007/go7007fw.bin`, reset the interface, verify the firmware interrupt, and optionally register the on-board I2C adapter.

Final registration calls `go7007_register_encoder()`: it registers the V4L2 device, initializes board-specific encoder registers, creates V4L2 controls, brings up the on-board I2C adapter if required, probes configured I2C subdevices, configures tuners and board routing quirks, initializes the V4L2 video node, and enables ALSA support for boards with audio.

Starting capture calls `go7007_start_encoder()` while holding the hardware lock. It configures motion-detection mode, builds the encode firmware image from current controls, transfers it, waits for firmware acknowledgement, enters data state, resets parser counters, and calls the transport-specific `go7007_stream_start()`.

Incoming compressed data is passed to `go7007_parse_video_stream()`. The parser detects MPEG or MJPEG frame boundaries, strips special timestamp/VBI chunks, decodes MODET motion maps, writes payload bytes into the active vb2 buffer, completes buffers at frame boundaries, and emits `V4L2_EVENT_MOTION_DET` when region status changes.

Device removal is tied to `v4l2_dev.release`; `go7007_remove()` unregisters V4L2, releases hardware interface resources, removes the I2C adapter, frees cached boot firmware, removes V4L2 state, and frees `struct go7007`.

## Dependencies

- Includes `go7007-priv.h` for core structs, board info, parser state constants, firmware helpers, HPI callbacks, V4L2 helpers, I2C helpers, and sound helpers.
- Uses Linux firmware loading, mutexes, wait queues, spinlocks, vmalloc/vb2 buffer access, I2C, and V4L2 event/control APIs.
- Depends on transport-specific implementations for `go7007_interface_reset()`, `go7007_stream_start()`, `go7007_write_interrupt()`, `go7007_send_firmware()`, and HPI interrupt operations.
- Firmware file `go7007/go7007fw.bin` is declared with `MODULE_FIRMWARE()`.

## Integration Points

- Exported symbols are used by USB and board-specific GO7007 modules.
- V4L2 subdevices are instantiated from `board_info->i2c_devs[]`; `sd_video` and `sd_audio` are stored for later routing/control.
- `go7007_v4l2_init()`, `go7007_v4l2_ctrl_init()`, and `go7007_v4l2_remove()` connect this core to userspace video nodes.
- `go7007_snd_init()` provides audio integration when board flags advertise audio.
- Motion detection integrates with V4L2 events using `V4L2_EVENT_MOTION_DET`.

## Risks

- Hardware-lock comments are part of the API contract: interrupt and address reads must be called with `hw_lock` held, while boot/register entry points must not be called with it already held.
- Firmware validation is minimal but critical; bad cached boot firmware is freed and must be reloaded cleanly.
- Registration lacks a single consolidated unwind path in this file, so failures after V4L2 registration rely on later release paths or callers to handle partial setup carefully.
- The stream parser has to preserve start-code bytes exactly while recognizing special chunks; off-by-one state changes can corrupt compressed output or lose frame boundaries.
- Motion-detection parsing writes and then subtracts 216 bytes from buffer usage, so buffer-size and MODET accounting must remain consistent.

## Test/Build Signals

- Build signals include successful linkage of the core `go7007.o` object and all exported symbols used by USB/board modules.
- Firmware boot success requires `go7007/go7007fw.bin` to load, pass the `WISGO7007FW` signature check, transfer, and return the expected interrupt value.
- Registration success logs "registering new" device messages and creates V4L2 controls, I2C subdevices, video nodes, and optional sound devices.
- Streaming tests should cover MJPEG, MPEG1/2, MPEG4, frame boundary detection, oversized-frame dropping, and buffer completion.
- Motion-detection tests should verify `V4L2_EVENT_MOTION_DET` region masks and frame sequence numbers when MODET is enabled.
