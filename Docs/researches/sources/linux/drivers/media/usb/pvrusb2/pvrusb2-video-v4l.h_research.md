# Research: sources/linux/drivers/media/usb/pvrusb2/pvrusb2-video-v4l.h

## Purpose
This header declares the pvrusb2-to-saa7115 V4L2 subdevice update hook.

## Important APIs/data structures
It includes `pvrusb2-hdw-internal.h` and declares `pvr2_saa7115_subdev_update(struct pvr2_hdw *, struct v4l2_subdev *)`.

## Control flow
There is no local control flow. Callers include the header and invoke the update hook when pvrusb2 hardware input state must be pushed to the video decoder subdevice.

## Dependencies
The declaration depends on `struct pvr2_hdw` and `struct v4l2_subdev` being visible through the included pvrusb2 internal hardware header.

## Integration points
The header is the compile-time interface from pvrusb2 hardware/subdevice orchestration into `pvrusb2-video-v4l.c`.

## Risks
Because it includes an internal hardware header, it is not a stable external API. Changes to pvrusb2 internals or V4L2 subdevice type visibility can affect users of this header.

## Test/build signals
Successful compilation of modules that register or update saa7115 subdevices is the main signal. Runtime behavior is validated by source routing changes in the C file.
