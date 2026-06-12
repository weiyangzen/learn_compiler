# Research: sources/linux/drivers/media/pci/ivtv/ivtv-ioctl.h

## Purpose
Declares the cross-file ioctl helper API used by ivtv stream setup, routing, control, and decoder paths. It is a small interface layer for functions implemented in `ivtv-ioctl.c`.

## Important APIs/Data Structures
Exports prototypes for VBI service expansion, OSD alpha programming, decoder playback speed, video-device ioctl binding, encoder/decoder standard selection, tuner frequency setting, and input selection. It forward-declares `struct ivtv` and relies on driver-wide definitions for `struct ivtv_stream`, V4L2 types, and `struct video_device`.

## Control Flow
There is no executable control flow in the header. Its inclusion enables other ivtv modules to call ioctl-side helpers without importing the whole implementation.

## Dependencies
Depends on the including translation unit having access to V4L2 definitions such as `struct v4l2_sliced_vbi_format`, `struct v4l2_frequency`, and `v4l2_std_id`, usually through `ivtv-driver.h` and media headers.

## Integration Points
`ivtv-streams.c` calls `ivtv_set_funcs` when preparing video devices. Stream and control paths call `ivtv_s_std_enc`, `ivtv_s_std_dec`, `ivtv_do_s_input`, and `ivtv_do_s_frequency` to reuse ioctl validation and hardware programming.

## Risks
The header exposes functions that assume driver locks or stream state are handled by callers. Calling them outside the ioctl serialization path can race with active capture/decode unless the caller applies equivalent guards.

## Test/Build Signals
Build signals are mostly compile/link checks: all prototypes must match `ivtv-ioctl.c`, and modules including this header must already include the needed V4L2 type definitions.
