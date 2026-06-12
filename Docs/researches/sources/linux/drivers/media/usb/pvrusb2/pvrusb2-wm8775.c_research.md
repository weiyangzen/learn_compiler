# Research: sources/linux/drivers/media/usb/pvrusb2/pvrusb2-wm8775.c

## Purpose
This file synchronizes pvrusb2 input selection with the WM8775 audio ADC V4L2 subdevice routing.

## Important APIs/data structures
The exported function is `pvr2_wm8775_subdev_update(struct pvr2_hdw *hdw, struct v4l2_subdev *sd)`. It uses `hdw->input_dirty`, `hdw->force_dirty`, and `hdw->input_val` to choose a simple audio input route.

## Control flow
On dirty or forced input state, the function maps `PVR2_CVAL_INPUT_RADIO` to route `1` and every other input to route `2`. It emits a chip trace and calls `sd->ops->audio->s_routing(sd, input, 0, 0)`.

## Dependencies
The file depends on pvrusb2 internal hardware state, pvrusb2 tracing, V4L2 subdevice APIs, and WM8775-compatible audio routing semantics exposed through `sd->ops->audio`.

## Integration points
It integrates with pvrusb2's subdevice update path and complements video routing by selecting the correct external audio ADC route for radio versus non-radio inputs.

## Risks
The routing model is intentionally coarse: only radio gets a distinct route. Missing `sd->ops->audio` or `s_routing` would cause a null dereference. Hardware variants with different WM8775 input wiring would require adjusted route values.

## Test/build signals
Build requires V4L2 subdevice audio ops visibility. Runtime signals are trace lines for `subdev wm8775 set_input` and correct audio capture when switching between radio and other inputs.
