# Research: sources/linux/drivers/media/pci/tw5864/tw5864-video.c

## Purpose
`tw5864-video.c` implements the V4L2 capture interface and H.264 encoder programming for each of the four TW5864 inputs. It owns vb2 queues, video-device registration, controls, frame-rate selection, encoder table upload, H.264 frame assembly, and motion-detection events.

## Important APIs/data structures
Important data is stored in `struct tw5864_input`, `struct tw5864_buf`, `struct tw5864_h264_frame`, and `struct tw5864_dev`. Public functions are `tw5864_video_init()`, `tw5864_video_fini()`, `tw5864_request_encoded_frame()`, and `tw5864_prepare_frame_headers()`. It defines V4L2 file/ioctl ops, vb2 ops, controls for brightness/contrast/saturation/hue/GOP/QP/motion detection, encoder quantization/VLC lookup tables, and motion-detection threshold grid metadata.

## Control flow
Initialization allocates four coherent VLC/MV DMA frame slots, uploads encoder tables, programs indirect timing/reset registers, configures global H.264 bus mappings and interrupts, initializes bottom-half work, and registers one video node per input. Streaming starts by enabling an input, computing resolution/standard-derived geometry, programming encoder and scaler registers, and enabling frame scheduling. The core timer ISR later calls `tw5864_request_encoded_frame()`, which writes per-input encoder registers, selects I-frame or P-frame behavior from GOP position, prepares software headers, points the encoder at the raw buffer, and starts a slice. Completion work syncs DMA buffers, calls `tw5864_handle_frame()`, copies/escapes VLC bytes into the userspace vb2 buffer, queues motion-detection events for triggered P-frames, and completes the buffer.

## Dependencies
The file depends on V4L2, videobuf2 contiguous memory, controls/events, DMA synchronization, workqueues, and TW5864 register helpers. It uses H.264 header helpers from `tw5864-h264.c` and indirect accessors from `tw5864-util.c`.

## Integration points
`tw5864-core.c` calls `tw5864_video_init()` during PCI probe and `tw5864_video_fini()` during remove. Core interrupt handlers share the H.264 frame ring and call `tw5864_request_encoded_frame()`. Userspace integrates through standard V4L2 ioctls, read/mmap/dmabuf streaming, controls, frame interval APIs, and motion-detection events.

## Risks
This is the highest-risk TW5864 file because it coordinates hardware scheduling, DMA buffers, software bitstream headers, V4L2 queues, and motion data. Several register values are reverse-engineered and comments document known P-frame visual artifacts. `tw5864_prepare_frame_headers()` can leave no current vb2 buffer when userspace under-queues. Buffer-space estimation includes emulation-prevention overhead but dropped frames are possible. QP indexes assume control bounds match lookup-table sizes. The default initialization writes `TW5864_INDIR_VIN_E(video_nr)` and `VIN_F(video_nr)`, so video device number versus input number should be reviewed carefully if changed.

## Test/build signals
Build signals include successful `tw5864.o` linkage and no missing vb2/V4L2 symbols. Runtime validation requires video-node registration for all inputs, V4L2 format and standard ioctls working, streamon/streamoff without leaked buffers, decodable H.264 output at NTSC/PAL dimensions, GOP and QP controls taking effect, motion events when thresholds are crossed, and no DMA sync or interrupt-ring overrun errors.
