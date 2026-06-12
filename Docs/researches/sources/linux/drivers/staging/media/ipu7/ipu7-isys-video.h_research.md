# Research: sources/linux/drivers/staging/media/ipu7/ipu7-isys-video.h

## Purpose
This header defines the ISYS capture video node, shared firmware stream object, pixel format table entries, and APIs used by queue, CSI, and platform code. It is the central data model for mapping media graph capture nodes to firmware stream handles and output pins.

## Important APIs/Data Structures
- `struct ipu7_isys_pixelformat` maps user pixel format, packed/unpacked bpp, media-bus code, and firmware format id.
- `struct sequence_info` stores SOF sequence/timestamp pairs for buffer timestamp matching.
- `struct output_pin_data` associates firmware output pins with a queue and ready callback.
- `struct ipu7_isys_stream` tracks source entity, firmware handle, VC, output pins, queues, streaming counts, completions, sequence state, and errors.
- `struct ipu7_isys_video` owns one `ipu7_isys_queue`, media pad, `video_device`, current pixel format, CSI2 receiver, stream pointer, and VC/DT.
- Prototypes expose format lookup, stream preparation, stream transitions, firmware open/close, video setup/init/cleanup, and stream lookup by handle/source.

## Control Flow
The header itself has no control flow. At runtime, video nodes own queues, queues attach to a stream during `STREAMON`, firmware responses address streams by handle, and output-pin callbacks finish buffers.

## Dependencies
It includes Linux atomic/completion/list/mutex helpers, media and V4L2 device headers, and local queue definitions. Firmware structures are forward-declared to avoid heavy ABI includes in the header.

## Integration Points
`ipu7-isys.h` embeds the stream array and includes this header. CSI2 receivers embed an array of `ipu7_isys_video` capture nodes. Queue code depends on stream queue lists and output-pin callbacks. ISR code queries streams by firmware handle and uses sequence/completion fields to notify waiting stream-control code.

## Risks
`IPU_INSYS_OUTPUT_PINS` bounds firmware pin arrays; firmware configs with more outputs would overflow if not validated by construction. `nr_queues`, `nr_streaming`, and `streaming` must remain consistent across all queues sharing one VC. Completion fields are reused across commands and must be reinitialized before each firmware request.

## Test/Build Signals
Compiler coverage validates cross-file structure access. Runtime signals are correct sharing of one `ipu7_isys_stream` across all capture queues for a VC, matching firmware pin ids to queues, and stable sequence/timestamp assignment during parallel SOF handling.
