# Research: sources/linux/drivers/media/pci/cx18/cx18-fileops.h

## Purpose
This header declares V4L2 file-operation and stream-ownership functions shared across cx18 stream setup, ioctl, ALSA integration, and driver cleanup.

## Important APIs/Data Structures
Declarations cover open/read/write/close, encoder poll, capture start/stop, mute/unmute, mmap, vb2 queue cleanup/timeout, and shared `cx18_claim_stream()`/`cx18_release_stream()` helpers. It references `struct file`, `struct cx18_open_id`, `struct cx18_stream`, `struct vm_area_struct`, and `enum vb2_buffer_state`.

## Control Flow
No runtime flow exists in the header. Its prototypes enable video-device fops/ioctl tables and auxiliary modules to call the fileops implementation.

## Dependencies
The including context must provide Linux file/VMA and V4L2/vb2 types, normally through `cx18-driver.h` and media headers.

## Integration Points
`cx18-ioctl.c` uses capture control helpers for encoder commands. Stream registration code assigns file operations. The ALSA module uses stream claiming/releasing through exported functions.

## Risks
Prototype mismatches with V4L2 or vb2 API changes would fail compilation. The declared `cx18_v4l2_write`, `cx18_v4l2_mmap`, and `cx18_clear_queue` are implemented outside this listed file set, so consumers must link the broader cx18 driver.

## Test/Build Signals
Build/link success confirms declarations match definitions. Runtime behavior is validated through open/read/poll/close and shared stream claim paths.
