# Research: sources/linux/drivers/media/pci/ivtv/ivtv-ioctl.c

## Purpose
Implements the V4L2 ioctl surface for ivtv encoder, decoder, radio, VBI, YUV, and OSD overlay devices. It translates user requests into ivtv state updates, subdevice calls, cx2341x control handler operations, firmware mailbox commands, and stream start/stop helpers.

## Important APIs/Data Structures
Key exported helpers are `ivtv_expand_service_set`, `ivtv_set_osd_alpha`, `ivtv_set_speed`, `ivtv_set_funcs`, `ivtv_s_std_enc`, `ivtv_s_std_dec`, `ivtv_do_s_frequency`, and `ivtv_do_s_input`. The file centers on `struct v4l2_ioctl_ops ivtv_ioctl_ops`, `struct v4l2_format`, `struct v4l2_decoder_cmd`, `struct v4l2_encoder_cmd`, `struct v4l2_framebuffer`, `struct ivtv`, `struct ivtv_stream`, and `struct ivtv_open_id`.

## Control Flow
Format callbacks validate, normalize, and optionally apply capture/output/VBI geometry. Input, output, frequency, tuner, and standard callbacks update driver state and route hardware. Encoder and decoder command callbacks call `ivtv_start_capture`, `ivtv_stop_capture`, `ivtv_start_decoding`, and stream stop helpers. Private ioctls dispatch through `ivtv_default` to YUV frame DMA and passthrough mode.

## Dependencies
Depends on ivtv mailbox, queue, fileops, VBI, routing, streams, YUV, GPIO, controls, cards, V4L2 events, tveeprom, and saa7127 interfaces.

## Integration Points
`ivtv_set_funcs` attaches this ioctl table to each `video_device` created by `ivtv-streams.c`. It drives `ivtv-routing.c`, `ivtv-streams.c`, `ivtv-yuv.c`, and subdevices via `ivtv_call_all`, `ivtv_call_hw`, and `v4l2_subdev_call`.

## Risks
Many callbacks reject changes while capture or decode is active; missing those guards can corrupt firmware state. Standard switching is timing-sensitive for decoder output. Private ioctls rely on trusted struct layouts and correct user pointers. Overlay state is shared with framebuffer/YUV handling.

## Test/Build Signals
Compile coverage should include `CONFIG_VIDEO_ADV_DEBUG` and compat ioctl configurations. Runtime signals include successful V4L2 querycap/format commands, capture/decode start-stop, standard switching without firmware lockups, VBI capability reporting, and private YUV DMA ioctls returning expected errors for bad buffers.
