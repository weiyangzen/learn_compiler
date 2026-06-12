# Research: sources/linux/drivers/media/usb/pvrusb2/pvrusb2-cs53l32a.c

## Purpose
Provides routing glue between PVRUSB2 input selection and the CS53L32A audio ADC subdevice used on OnAir devices.

## Important APIs/Data Structures
- `struct routing_scheme` maps PVRUSB2 input values to CS53L32A input numbers.
- `routing_scheme1` covers TV/radio/composite/S-Video for the OnAir routing scheme.
- `pvr2_cs53l32a_subdev_update()` is the exported update hook.

## Control Flow
On dirty or forced input changes, the update hook validates the routing scheme and input index, logs the selected input, and calls `sd->ops->audio->s_routing(sd, input, 0, 0)`.

## Dependencies
Uses internal PVRUSB2 hardware state, PVRUSB2 debug tracing, V4L2 common headers, and the V4L2 subdevice audio routing operation.

## Integration Points
Used by PVRUSB2 chip-management code when a device descriptor identifies `PVR2_ROUTING_SCHEME_ONAIR` and a CS53L32A client is present.

## Risks
Invalid route selection only logs and returns. The hook assumes the audio subdevice implements `s_routing`; no null-checking is performed on nested ops.

## Test/Build Signals
Build should link the hook into `pvrusb2.o`. Runtime tests should switch inputs on OnAir hardware and verify audio routing follows the selected source.
