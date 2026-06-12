# Research: sources/linux/drivers/media/usb/pvrusb2/pvrusb2-cx2584x-v4l.c

## Purpose
Maps PVRUSB2 input selections to CX25840/CX2584x video and audio subdevice routing values for several hardware routing schemes.

## Important APIs/Data Structures
- `struct routing_scheme_item` stores one video input and one audio input.
- `routing_scheme0`, `routing_schemegv`, `routing_schemeav400`, and `routing_scheme160xxx` cover Hauppauge, Gotview, AV400, and Hauppauge 160xxx-style devices.
- `pvr2_cx25840_subdev_update()` is the exported routing update hook.

## Control Flow
When input routing is dirty or forced, the hook reads `hdw->hdw_desc->signal_routing_scheme`, validates the selected scheme/input, extracts the video/audio route pair, logs it, then calls the subdevice video and audio `s_routing` operations.

## Dependencies
Uses `cx25840.h` routing constants, PVRUSB2 internal hardware descriptors, V4L2 common headers, and PVRUSB2 trace macros.

## Integration Points
Invoked by PVRUSB2 subdevice-management code when CX25840-like hardware is present. The routing scheme IDs come from `pvrusb2-devattr.h` descriptors.

## Risks
No null checks are performed for `sd->ops->video` or `sd->ops->audio`. Incorrect routing tables can silently produce wrong input video/audio. Invalid schemes only log and return.

## Test/Build Signals
Build requires CX25840 driver interface headers. Runtime validation should switch every supported input on each routing scheme and verify both video and audio paths.
