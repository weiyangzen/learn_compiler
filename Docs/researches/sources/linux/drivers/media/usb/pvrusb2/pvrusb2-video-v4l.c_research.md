# Research: sources/linux/drivers/media/usb/pvrusb2/pvrusb2-video-v4l.c

## Purpose
This file connects pvrusb2 input selection to the V4L2 saa7115 subdevice routing API. It selects the proper saa7115 analog input route when the pvrusb2 hardware input changes or is force-refreshed.

## Important APIs/data structures
The central local type is `struct routing_scheme`, which pairs an input-value-to-route table with a count. Two static route maps are provided for Hauppauge and OnAir signal-routing schemes. The exported function is `pvr2_saa7115_subdev_update(struct pvr2_hdw *, struct v4l2_subdev *)`.

## Control flow
`pvr2_saa7115_subdev_update()` checks `hdw->input_dirty` or `hdw->force_dirty`. If routing is needed, it selects the scheme from `hdw->hdw_desc->signal_routing_scheme`, validates the current `hdw->input_val`, maps it to an `SAA7115_*` route, and calls `sd->ops->video->s_routing(sd, input, 0, 0)`.

## Dependencies
The file depends on `pvrusb2-hdw-internal.h` for `struct pvr2_hdw` internals, `pvrusb2-debug.h` for tracing, V4L2 subdevice definitions, and `<media/i2c/saa7115.h>` for route constants.

## Integration points
The function is intended for the pvrusb2 hardware/subdevice update path. It is called when pvrusb2 wants chip-level video routing synchronized with the selected driver input.

## Risks
The code trusts `sd->ops->video->s_routing` to exist. Invalid routing scheme IDs or input values only emit a warning and skip routing, leaving the previous chip route in place. Route-table correctness is hardware-model-specific.

## Test/build signals
Build signals include availability of saa7115 route constants and V4L2 subdevice ops. Runtime signals include trace output for `subdev v4l2 set_input()` and correct video source switching for TV, radio-muted video, composite, and S-Video inputs.
