# Research: sources/linux/drivers/media/usb/pvrusb2/pvrusb2-audio.c

## Purpose
Provides routing glue between PVRUSB2 hardware input selection and the MSP3400 audio subdevice.

## Important APIs/Data Structures
- `struct routing_scheme` maps PVRUSB2 input enum values to MSP3400 routing constants.
- `routing_scheme0` covers TV, radio, composite, and S-Video for the Hauppauge routing scheme.
- `pvr2_msp3400_subdev_update()` is the exported update hook.

## Control Flow
When `input_dirty` or `force_dirty` is set, the update hook looks up the device's `signal_routing_scheme`, validates `hdw->input_val`, selects the mapped MSP input, and calls `sd->ops->audio->s_routing()`.

## Dependencies
Includes internal hardware definitions, PVRUSB2 trace macros, V4L2 common headers, and MSP3400 media driver interface constants.

## Integration Points
Called by the PVRUSB2 hardware/subdevice management path when inputs change or routing is forced. It depends on `pvrusb2-devattr.h` routing scheme IDs through the internal hardware descriptor.

## Risks
Invalid routing scheme or input only logs a warning and leaves the subdevice unchanged. The hook assumes `sd->ops->audio->s_routing` exists for the MSP3400 subdevice.

## Test/Build Signals
Build requires MSP3400 interface headers. Runtime signals are trace logs for subdevice routing and correct audio source changes for TV/radio/composite/S-Video.
