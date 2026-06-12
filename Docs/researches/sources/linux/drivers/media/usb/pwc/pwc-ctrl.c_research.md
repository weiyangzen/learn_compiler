# Research: sources/linux/drivers/media/usb/pwc/pwc-ctrl.c

## Purpose
This file sends vendor USB control messages to PWC cameras and selects camera video modes across Nala, Timon, and Kiara device families.

## Important APIs/data structures
Important public functions include `pwc_set_video_mode()`, `pwc_get_fps()`, `pwc_get_u8_ctrl()`, `pwc_set_u8_ctrl()`, `pwc_get_s8_ctrl()`, `pwc_get_u16_ctrl()`, `pwc_set_u16_ctrl()`, `pwc_button_ctrl()`, `pwc_camera_power()`, and `pwc_set_leds()`. Local mode tables include `Nala_table` from `pwc-nala.h`, while Timon and Kiara tables are declared by their headers. `struct Nala_table_entry` stores alternate setting, compression flag, and a 3-byte mode command.

## Control flow
`pwc_set_video_mode()` maps requested dimensions to a PWC size, dispatches to the codec-family-specific mode setter, and computes `frame_total_size`. Nala, Timon, and Kiara setters clamp frame rates, select supported alternate settings and compression levels, optionally send USB stream-control commands, initialize decompressor state when compressed YUV is requested, and update `pdev` frame metadata. Generic get/set helpers wrap USB control transfers and decode one- or two-byte values.

## Dependencies
The file depends on USB control transfer APIs through `usb_control_msg()`, device state in `struct pwc_device`, mode tables in `pwc-nala.h`, `pwc-timon.h`, and `pwc-kiara.h`, decompressor initializers in `pwc-dec1.h` and `pwc-dec23.h`, and V4L2 pixel format constants.

## Integration points
`pwc-if.c` uses `pwc_set_video_mode()` during probe and isochronous startup, plus `pwc_camera_power()` and `pwc_set_leds()` around streaming. `pwc-v4l.c` uses the control helpers to implement V4L2 controls and format/interval negotiation. `pwc-uncompress.c` consumes `pdev->vbandlength`, `frame_size`, `cmd_buf`, and pixel-format state set here.

## Risks
Video mode selection must stay consistent with hardware packet sizes and USB alternate settings, or streaming can fail or overflow frame buffers. Kiara uses a special command endpoint (`4`) despite video endpoint `5`. Codec1 compressed YUV initialization exists even though decompression is not implemented in `pwc-uncompress.c`. USB control failures propagate inconsistently depending on caller context.

## Test/build signals
Build signals include successful inclusion of Nala table data and links to Kiara/Timon tables. Runtime signals include probe-time default mode setup, correct format and frame interval setting, successful fallback to higher compression on bandwidth errors, LED/power control effects, and successful V4L2 control read/write transactions.
