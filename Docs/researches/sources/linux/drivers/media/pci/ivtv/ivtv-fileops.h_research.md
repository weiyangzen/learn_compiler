# Research: sources/linux/drivers/media/pci/ivtv/ivtv-fileops.h

## Purpose
`ivtv-fileops.h` declares the V4L2 file operation entry points and stream ownership helpers implemented in `ivtv-fileops.c`. It is the internal interface used by stream registration, companion modules, and other ivtv code that needs to start/stop streams or mute audio.

## Important APIs/Data Structures
- V4L2 entry points: `ivtv_v4l2_open`, `ivtv_v4l2_read`, `ivtv_v4l2_write`, `ivtv_v4l2_close`, `ivtv_v4l2_enc_poll`, and `ivtv_v4l2_dec_poll`.
- Stream lifecycle helpers: `ivtv_start_capture`, `ivtv_stop_capture`, and `ivtv_start_decoding`.
- Audio helpers: `ivtv_mute` and `ivtv_unmute`.
- Shared stream ownership APIs: `ivtv_claim_stream` and `ivtv_release_stream`, noted as shared with the `ivtv-alsa` module.

## Control Flow
The header has no executable flow. Its declared functions are called by video device file operations, ioctl/stream management paths, and ALSA integration. The claim/release functions form a shared ownership protocol around `struct ivtv_stream`.

## Dependencies
It assumes kernel file, poll, userspace pointer, ssize, and ivtv type declarations are visible through including context, normally `ivtv-driver.h`. The declarations depend on `struct ivtv_open_id`, `struct ivtv_stream`, and `struct ivtv`.

## Integration Points
- `ivtv-driver.c` includes this header for exported fileops and first-open integration.
- Stream registration code uses these functions to populate V4L2 device operations.
- ALSA or other companion paths use the claim/release helpers to coordinate stream use.
- Close/remove paths rely on these declarations to stop active capture/decode paths cleanly.

## Risks
This header exposes ownership helpers outside `ivtv-fileops.c`; misuse can bypass the locking expectations in the implementation. Signature drift would break stream registration or ALSA integration. Any caller must honor stream type restrictions enforced by the implementation.

## Test/Build Signals
Compilation validates prototype consistency. Runtime validation comes from successful V4L2 open/read/write/poll/close behavior and from ALSA/shared stream consumers being able to claim and release streams without conflicts.
