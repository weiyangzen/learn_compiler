# Research: sources/linux/drivers/staging/media/ipu7/ipu7-isys-queue.h

## Purpose
This header defines the queue and buffer types that connect V4L2 videobuf2 capture queues to IPU7 ISYS firmware buffer sets. It also exposes the queue helper APIs used by video and interrupt code.

## Important APIs/Data Structures
- `struct ipu7_isys_queue` wraps a `vb2_queue`, list node, spinlock, incoming and active buffer lists, and firmware output pin id.
- `struct ipu7_isys_buffer` is the per-buffer list node plus a `str2mmio_flag` error marker.
- `struct ipu7_isys_video_buffer` embeds a `vb2_v4l2_buffer`, ISYS buffer metadata, and mapped DMA address.
- `struct ipu7_isys_buffer_list` groups buffers across queues for one firmware capture command.
- Conversion macros bridge between vb2 buffers, ISYS buffers, video buffers, and queues.
- Public helpers queue grouped buffers, convert grouped buffers to firmware ABI payloads, complete ready buffers, and initialize queues.

## Control Flow
The header has no direct execution. Its structures are allocated as part of video node queue setup, filled during vb2 buffer lifecycle callbacks, moved between incoming/active lists during streaming, and completed from firmware response handling.

## Dependencies
It includes Linux list/spinlock/atomic utilities and `videobuf2-v4l2.h`. Firmware response and buffer-set types are forward-declared to keep the header narrow.

## Integration Points
`ipu7-isys-video.h` embeds `struct ipu7_isys_queue` in every capture node. `ipu7-isys-queue.c` implements the declared operations. `ipu7-isys-video.c` configures `fw_output` through stream pin setup, and `ipu7-isys.c` indirectly returns firmware message buffers that carry the generated `ipu7_insys_buffset`.

## Risks
The container macros assume stable embedding relationships; changing structure layout or embedding names without updating macros would break conversions. The active/incoming flags are bitmask controls for list movement and buffer completion, so invalid flag combinations can corrupt queue state. The single-plane DMA address model must match the current supported formats.

## Test/Build Signals
Compiler coverage should catch missing forward declarations and macro misuse. Runtime coverage comes from vb2 allocation/queue/stream tests that exercise both normal completion and stream failure/error return paths.
