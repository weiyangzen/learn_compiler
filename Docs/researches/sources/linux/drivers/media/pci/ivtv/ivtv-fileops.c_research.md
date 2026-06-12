# Research: sources/linux/drivers/media/pci/ivtv/ivtv-fileops.c

## Purpose
`ivtv-fileops.c` implements the V4L2 file operation behavior for ivtv stream devices. It handles open, close, read, write, poll, stream claiming/releasing, capture start/stop, decode start/stop, buffer movement, VBI insertion into MPEG reads, YUV/MPEG decoder writes, radio mode transitions, and mute/unmute behavior.

## Important APIs/Data Structures
- `ivtv_claim_stream()` and `ivtv_release_stream()` manage exclusive ownership of an `ivtv_stream`, including automatic internal VBI stream claiming for MPEG capture/decode.
- `ivtv_start_capture()` and `ivtv_stop_capture()` start and stop encoder streams, including embedded VBI capture.
- `ivtv_start_decoding()` and internal `ivtv_stop_decoding()` start/stop decoder streams and set playback speed/output mode.
- `ivtv_v4l2_open()`, `ivtv_v4l2_close()`, `ivtv_v4l2_read()`, `ivtv_v4l2_write()`, `ivtv_v4l2_enc_poll()`, and `ivtv_v4l2_dec_poll()` are the exported file operation entry points.
- Internal helpers such as `ivtv_get_buffer()`, `ivtv_copy_buf_to_user()`, `ivtv_schedule()`, `ivtv_schedule_dma()`, `ivtv_update_pgm_info()`, and `ivtv_dualwatch()` coordinate queue state and data transfer.
- `struct ivtv_open_id`, `struct ivtv_stream`, `struct ivtv_buffer`, and `struct ivtv_queue` are the main state containers.

## Control Flow
Open first calls `ivtv_init_on_first_open()`, checks firmware health, rejects conflicting MPEG/YUV decoder opens, optionally allocates UDMA for YUV output, allocates an open ID, registers a V4L2 file handle, and switches radio/YUV/MPEG mode state as needed. Read acquires `serialize_lock`, starts capture if necessary, then repeatedly pulls full or leftover buffers, processes byte swapping/VBI insertion, copies data to userspace, and recycles buffers. Write claims a decoder stream, selects output mode, starts decoding, fills buffers from userspace, schedules DMA when firmware requests data, and handles YUV frame sizing/UDMA shortcuts. Poll may lazily start capture on encoder reads and reports event/data/write readiness. Close stops radio mode, removes the file handle, stops capture or decode if this descriptor owns the stream, releases associated VBI streams, and frees the open ID.

## Dependencies
The file depends on many internal modules: queue manipulation, UDMA, IRQ, VBI, mailbox, routing, streams, YUV, ioctl, cards, firmware, and I2C. It depends on V4L2 event/file-handle APIs, Linux poll flags, userspace copy helpers, wait queues, locks, and SAA7115 crystal-frequency controls. Firmware command constants are used through `ivtv_vapi()`.

## Integration Points
- Stream setup code installs these functions into V4L2 video devices.
- Firmware and stream-control modules provide `ivtv_start_v4l2_encode_stream()`, `ivtv_stop_v4l2_encode_stream()`, `ivtv_start_v4l2_decode_stream()`, and decode stop support.
- VBI code processes raw/sliced VBI data and writes VBI output.
- YUV and UDMA code provide direct frame streaming and YUV close/setup behavior.
- Routing code handles input/audio changes for radio and standard changes.
- IRQ/DMA code fills queues and wakes wait queues consumed here.

## Risks
Stream ownership and internal VBI ownership are subtle; incorrect release paths can leave streams claimed or interrupts enabled. Read/write paths drop and reacquire `serialize_lock` while sleeping, so state can change around waits. MPEG VBI insertion scans stream bytes for pack headers, making boundary conditions risky. YUV writes depend on `dma_data_req_size` being valid and synchronized with firmware requests. Close paths must distinguish externally opened VBI streams from internally used VBI streams. Poll can start capture as a side effect, which may surprise callers but is part of legacy behavior.

## Test/Build Signals
Build validates file operation signatures and internal helper availability. Runtime tests should cover blocking and nonblocking reads/writes, open/close races, simultaneous stream claims, MPEG capture with and without VBI insertion, raw and sliced VBI reads, decoder MPEG/YUV writes, poll readiness, radio open/close transitions, firmware-dead open rejection, and cleanup after interrupted waits.
