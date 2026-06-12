# Research: sources/linux/drivers/media/usb/go7007/go7007-priv.h

## Purpose
`go7007-priv.h` is the private shared contract for the GO7007 driver family. It defines board metadata, transport operations, video buffers, parser state, encoder runtime state, custom controls, and cross-file function prototypes used by firmware, USB, V4L2, I2C, and ALSA components.

## Important APIs/Data Structures
- Board IDs such as `GO7007_BOARDID_MATRIX_II`, `GO7007_BOARDID_SENSORAY_2250`, and `GO7007_BOARDID_ADS_USBAV_709` select board-specific paths.
- Board flags describe audio, on-board I2C, and tuner presence; sensor/audio flags describe timing, polarity, bus mode, audio word format, and clocking.
- `struct go7007_board_info` stores board capabilities, I2C client descriptors, input routing, audio routing, and sensor geometry.
- `struct go7007_hpi_ops` abstracts hardware transport operations: reset, interrupt read/write, stream start/stop, firmware send, command send, and release.
- `struct go7007_buffer` extends `vb2_v4l2_buffer` with queue linkage, frame offset, and motion-detection activity.
- `enum go7007_parser_state` captures stream parser states for elementary stream parsing.
- `struct go7007` is the central device state shared across subsystems.

## Control Flow
This header does not execute code, but it defines the call graph contract. Transport wrappers such as `go7007_interface_reset()`, `go7007_write_interrupt()`, `go7007_stream_start()`, and `go7007_send_firmware()` dispatch through `go->hpi_ops`. The prototypes separate responsibilities across implementation files: encoder core, firmware construction, I2C adapter registration, V4L2 registration/control, and ALSA registration/removal.

## Dependencies
- V4L2 device, control, file-handle, and videobuf2 headers.
- Kernel list, mutex, spinlock, waitqueue, and I2C types through including translation units.
- Internal implementation files must agree on the exact layout of `struct go7007`.

## Integration Points
Every GO7007 source in this work item either includes this header directly or depends on its contracts indirectly. `go7007-usb.c` fills board info and HPI operations, `go7007-v4l2.c` consumes buffer/control/video fields, `go7007-fw.c` consumes encoder config fields, `go7007-i2c.c` owns the `i2c_adapter`, `snd-go7007.c` uses audio callback/context fields, and `s2250-board.c` reaches board-private USB context through `hpi_context`.

## Risks
- `struct go7007` is a broad shared mutable object; lock discipline is distributed across source files and not enforced by the type system.
- The comment before HPI macros mentions an `hpi_lock` mutex, while the struct exposes `hw_lock`; this can confuse maintainers reviewing locking requirements.
- The source contains two `modet_map[1624]` declarations in `struct go7007`, which is a build-breaking duplicate member in standard C unless this tree carries an external fix or the file is not compiled.
- Custom V4L2 control IDs are defined relative to `V4L2_CID_DETECT_CLASS_BASE`; collisions must be avoided if motion-detection controls evolve.

## Test/Build Signals
- The strongest build signal is whether all GO7007 translation units compile against this header without duplicate-field or prototype mismatches.
- Runtime signals include successful allocation, board update, V4L2 registration, I2C registration, and optional ALSA registration using this shared state.
- Static analysis should focus on lock ordering around `hw_lock`, `queue_lock`, `serialize_lock`, and `spinlock`.
